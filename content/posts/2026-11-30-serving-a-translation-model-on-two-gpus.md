---
title: Serving a translation model on two GPUs
date: 2026-11-30
summary: Pin the CUDA build, benchmark GPU layouts, and replay requests from an actual PDF.
tags: [Engineering, Operations]
---

## 1. Verify the model and CUDA build

Download [Index-NativeLong-9B v1.1 Q4_K_M](https://modelscope.cn/models/IndexTeam/Index-Nailong-9B-GGUF) and its pinned [SHA-256 manifest](https://modelscope.cn/models/IndexTeam/Index-Nailong-9B-GGUF/resolve/6587c532378a6c441a70e3080e1ded17a0cfb1ec/SHA256SUMS.txt). Run from the download directory. Put the verified file on local storage for inference.

```sh
MODEL=./Index-Nailong-9B.Q4_K_M.gguf
awk '$2 == "Index-Nailong-9B.Q4_K_M.gguf"' SHA256SUMS.txt | sha256sum -c -
nvidia-smi --query-gpu=index,name,compute_cap,memory.total --format=csv
nvidia-smi topo -m
nvidia-smi topo -p2p r
pixi global install -c conda-forge -e nativelong --expose nativelong-server=llama-server \
  --expose nativelong-bench=llama-bench 'llama.cpp=12418=cuda129_hf13ba38_0'
nativelong-server --version
nativelong-bench -m "$MODEL" -dev CUDA0 -sm none -ngl 99 -fa on -t 4 \
  -b 1024 -ub 256 -p 2048 -n 96 -r 2
```

Recorded: 5,629,108,800 bytes; two 12 GiB TITAN Xp cards, `sm_61`, separate NUMA nodes, no GPU peer-to-peer access. `nvidia-smi` reported CUDA 13.0 for the driver. The CUDA 13.4 build found both GPUs but failed at warm-up with `no kernel image`. [CUDA Toolkit 13.0 removed Pascal offline compilation and library support](https://docs.nvidia.com/cuda/archive/13.0.0/cuda-toolkit-release-notes/index.html#deprecated-architectures). The CUDA 12.9 build reported `3c5eb7f` and ran without a driver change.

## 2. Compare serving layouts

Set `KEY_FILE` to a private credential file. Use the [publisher's greedy chat settings](https://huggingface.co/IndexTeam/Index-Nailong-9B-GGUF#usage), thinking off, and FP16 KV. This CLI's `--top-k 0` disables the filter, equivalent to `top_k=-1` in the publisher's document client.

```bash
common=( -m "$MODEL" --alias local-translator --host 127.0.0.1
  --api-key-file "$KEY_FILE" -ngl all --fit off -fa on -ctk f16 -ctv f16
  -b 512 -ub 256 --no-kv-unified --no-context-shift --cache-ram 0 --no-ui
  --jinja --reasoning off --seed 42 --temp 0 --top-k 0 --top-p 1
  --min-p 0 --repeat-penalty 1 --presence-penalty 0 --frequency-penalty 0 )
nativelong-server "${common[@]}" -dev CUDA0 -sm none -c 32768 -np 4 --port 18080
```

For [layer splitting](https://github.com/ggml-org/llama.cpp/blob/b12418/docs/multi-gpu.md), replace the device and split options with `-dev CUDA0,CUDA1 -sm layer -ts 1,1`. For replicas, start one process per GPU on different ports with `-sm none -c 16384 -np 2`. Stop each layout before reusing its ports. Each slot reserves 8,192 tokens for input and output combined.

Send the same eight short academic prompts directly to the backends in three rounds. Keep four requests in flight, two per replica, with prompt caching disabled. Check numbers, references and meaning:

```bash
curl -fsS http://127.0.0.1:18080/v1/chat/completions \
  --header @<(printf 'Authorization: Bearer %s\n' "$(<"$KEY_FILE")") \
  -H 'Content-Type: application/json' \
  -d '{"model":"local-translator","cache_prompt":false,"max_tokens":1024,
       "messages":[{"role":"user","content":"Translate into Simplified Chinese. Keep 1.7% and [12] unchanged. Output only the translation.\n\nThe correction did not reduce the error below 1.7% [12]."}]}'
```

Divide total `usage.completion_tokens` by batch wall time, including prefill. Take the median across rounds. With eight requests per round, nearest-rank P95 is the slowest request.

| Layout at concurrency 4 | Output tokens/s | Slowest request per round |
| --- | ---: | ---: |
| One GPU | 81.5 | 3.51 s |
| Two GPUs, layer split | 88.6 | 3.25 s |
| Two GPUs, one replica each | 127.4 | 2.05 s |

Select replicas. One in-flight request took about 1.4 s on one GPU or with layer splitting. Affinity and thread layout also changed across the three runs.

## 3. Check CPU-only inference

Pick eight physical cores on one NUMA node. Keep the same GGUF and disable GPU offload:

```sh
nativelong-bench -m "$MODEL" -dev none -ngl 0 -t 8 \
  -p 128 -n 16 -r 1 --no-warmup
```

Recorded on Xeon E5-2640 v4: 1.38 prompt tok/s and 1.12 output tok/s. Leave CPU inference out of the GPU queue; run PDF parsing, layout and output generation on CPU.

## 4. Replay PDF requests and set the slot count

Extract pages 1–3 of the [WMT24 findings](https://aclanthology.org/2024.wmt-1.1.pdf) with `qpdf input.pdf --pages . 1-3 -- sample.pdf`. Translate with `OpenAICompatible` pointed at the loopback gateway. Disable the PDF result cache and forward `cache_prompt: false`. Record request bodies and responses for this public fixture; do not record authorization headers. Separate the 33 translation requests from the 10 glossary requests before replay. The initial PDF run took 99.1 s and passed `qpdf --check`.

Repeat the 33 saved translation requests twice per profile, with 12 in flight through Caddy `least_conn`. Restart the two workers for each profile and confirm `/props` reports 32,768 tokens per slot. Set `-c $((32768 * slots)) -np "$slots"` on each GPU. Keep decoding and batches fixed.

| Slots per GPU | Output tok/s | P95 completion | Free MiB per GPU at startup |
| ---: | ---: | ---: | ---: |
| 2 | 121.7 | 28.4 s | 4,974–4,981 |
| 4 | 143.2 | 29.1 s | 2,826–2,833 |
| 6 | 143.7 | 35.6 s | 670–677 |

Each profile completed 66 requests without truncation. The captured inputs reached 1,458 tokens, not the 32K slot limit. Set `-c 131072 -np 4` per GPU. At 20 in flight, repeat the replay: 66/66 succeeded without truncation at 140.7 output tok/s and 41.0 s P95. Of those, 53 matched the captured responses byte for byte; this is not a translation-quality score.

## 5. Restart one worker independently

Run two `nativelong-worker@.service` instances and a separate Caddy unit. Give each `Restart=on-failure`, and attach them to a common target with `PartOf` so explicit target stops still stop all three. Do not make either worker require the other. Bind the gateway and workers to loopback and require the API key at both workers. In Caddy, use `least_conn`, check `/health` every 2 s, set `unhealthy_request_count 12` with `fail_duration 5s`, and disable proxy retries.

```sh
systemd-analyze --user verify "$UNIT_DIR"/nativelong*.service "$UNIT_DIR/nativelong.target"
systemctl --user link --runtime "$UNIT_DIR"/nativelong*.service "$UNIT_DIR/nativelong.target"
systemctl --user start nativelong.target
systemctl --user show nativelong-worker@{0,1}.service nativelong-gateway.service -p MainPID
systemctl --user kill --kill-who=main --signal=SIGKILL nativelong-worker@0.service
```

Inject the failure in a test window. Repeat the authenticated request and check the PIDs and `/health` on both workers. Recorded: one 502, then a successful translation; both workers were healthy after 5.5 s. The peer and gateway PIDs did not change. Runtime links do not survive reboot.

## 6. Run two PDF jobs

Keep PDF processing on the application host. For a separate local profile, set both `OpenAICompatible` base URLs to the loopback gateway `/v1`; when running on another host, forward the loopback port over SSH. Set the `[translation]` values:

```toml
qps = 20
pool_max_workers = 4
term_qps = 10
term_pool_max_workers = 4
```

Start two separate jobs with translation caching off. Verify both output files with `qpdf --check` and compare `pdfinfo` page counts. The three-page paper and one-page figure fixture completed together in 167 s, including CLI startup. All recorded model calls succeeded without truncation. The public GUI still uses its existing provider. Its Gradio job limit is separate from the per-PDF worker settings.
