---
title: Serving a translation model on two GPUs
date: 2026-11-30
summary: Check that GPU kernels run, compare layer splitting with two replicas, and test what a local translation service can actually deliver.
tags: [Engineering, Operations]
---

The two GPUs were fastest when each ran a full copy of the model. The 5.63 GB Q4_K_M weights fit on either 12 GiB TITAN Xp, and separate translation requests can run independently. At four concurrent requests, two replicas delivered 56% more output tokens per second than one card. That made replication the default for this workload, not a proven performance ceiling.

## Check that the kernels run

`nvidia-smi` reported CUDA 13.0, the version supported by the driver. That does not tell you which GPU architectures the application was built for. The CUDA 13.4 build of llama.cpp found both Pascal cards (`sm_61`) and loaded the weights. It failed at warm-up with `no kernel image is available for execution on the device`.

[CUDA Toolkit 13.0 dropped Pascal offline compilation and library support](https://docs.nvidia.com/cuda/archive/13.0.0/cuda-toolkit-release-notes/index.html#deprecated-architectures). I kept the driver and used the conda-forge `llama.cpp` package `12418`, build `cuda129_hf13ba38_0`, in a separate Pixi environment. The binary reported commit `3c5eb7f`. Pin the build as well as the package version: the CUDA 13.4 build of the same package did not work on these cards.

Start with a real generation test using the binary you plan to serve with. Point `MODEL` at the official [Index-NativeLong-9B v1.1 Q4_K_M GGUF](https://modelscope.cn/models/IndexTeam/Index-Nailong-9B-GGUF). Check the downloaded file against the publisher's [SHA-256 manifest](https://modelscope.cn/models/IndexTeam/Index-Nailong-9B-GGUF/resolve/6587c532378a6c441a70e3080e1ded17a0cfb1ec/SHA256SUMS.txt).

```sh
nvidia-smi --query-gpu=index,name,compute_cap,memory.total --format=csv
nvidia-smi topo -m
nvidia-smi topo -p2p r
llama-server --version
llama-bench -m "$MODEL" -dev CUDA0 -sm none -ngl 99 -fa on -t 4 \
  -b 1024 -ub 256 -p 2048 -n 96 -r 2
```

The cards sat on different NUMA nodes, and CUDA peer-to-peer access was unavailable. [Layer splitting](https://github.com/ggml-org/llama.cpp/blob/b12418/docs/multi-gpu.md) puts part of one model on each card. It can help when a model or its cache does not fit on one card. Replication spends more memory on weights so independent requests can run without passing intermediate results across GPUs.

## Compare three layouts

Use the same weights, prompts and decoding settings. I kept the [publisher's greedy decoding and chat template](https://huggingface.co/IndexTeam/Index-Nailong-9B-GGUF#usage), disabled thinking, and used an FP16 KV cache. The publisher's document client uses `top_k=-1` to disable the filter; this llama.cpp build uses `--top-k 0`.

This Bash example starts the single-GPU baseline. Use your own `MODEL` path and a private `KEY_FILE` containing an API key. Close each setup before reusing its ports.

```bash
common=( -m "$MODEL" --alias local-translator --host 127.0.0.1
  --api-key-file "$KEY_FILE" -ngl all --fit off -fa on -ctk f16 -ctv f16
  -b 512 -ub 256 --no-kv-unified --no-context-shift --cache-ram 0 --no-ui
  --jinja --reasoning off --seed 42 --temp 0 --top-k 0 --top-p 1
  --min-p 0 --repeat-penalty 1 --presence-penalty 0 --frequency-penalty 0 )
llama-server "${common[@]}" -dev CUDA0 -sm none -c 32768 -np 4 --port 18080
```

For the layer split, use `-dev CUDA0,CUDA1 -sm layer -ts 1,1` and leave `-c 32768 -np 4` unchanged. For replicas, start two processes on different ports, each with `-sm none -c 16384 -np 2`, selecting a different CUDA device in each. With a separate KV allocation per slot, all three setups give each slot 8,192 tokens for the prompt and output combined.

Send identical requests directly to the backends with `cache_prompt: false`. Keep four requests in flight while work remains, two per replica in the two-process run. Use the same input list and output budget, time the entire batch, and divide the sum of `usage.completion_tokens` by elapsed seconds. For example, this request checks whether the model preserves a value, a citation and a negation:

```bash
curl -fsS http://127.0.0.1:18080/v1/chat/completions \
  --header @<(printf 'Authorization: Bearer %s\n' "$(<"$KEY_FILE")") \
  -H 'Content-Type: application/json' \
  -d '{"model":"local-translator","cache_prompt":false,"max_tokens":1024,
       "messages":[{"role":"user","content":"Translate into Simplified Chinese. Keep 1.7% and [12] unchanged. Output only the translation.\n\nThe correction did not reduce the error below 1.7% [12]."}]}'
```

## Read the numbers

Each layout ran the same eight short academic translation prompts three times. The table reports medians across those rounds. This is batch throughput, including prompt processing and request time, not decode speed. The latency column is the median of each round's slowest request: with eight observations, nearest-rank P95 is just the maximum. The test did not measure time to first token.

| Layout at concurrency 4 | Output tokens/s | Slowest request per round |
| --- | ---: | ---: |
| One GPU | 81.5 | 3.51 s |
| Two GPUs, layer split | 88.6 | 3.25 s |
| Two GPUs, one replica each | 127.4 | 2.05 s |

With one request in flight, both the one-card and layer-split runs had median completion times near 1.4 s. The comparison changed CPU affinity and threads per process too, so it shows which setup won, not how much of the gain came from avoiding cross-GPU transfers.

## Verify the serving path

The deployed test service put a loopback Caddy gateway in front of the two replicas. `least_conn` routed requests to the backend with fewer active requests, not the one with fewer tokens left to generate. The workers required an API key. The public site's translator was not switched to this endpoint.

Each serving process used `-c 65536 -np 2`: two 32,768-token slots, at about 7.0 GiB per GPU after startup. That is a different allocation from the 8K comparison. One four-concurrent batch through the gateway reached about 128 output tokens/s. A separate request used 597 prompt tokens and 432 output tokens with 32K slots configured. Neither test fills those slots or establishes capacity for long documents.

All eight synthetic cases passed the checks for their specified terms, numbers, citations or markup. A separate one-page PDF took 20.50 s through pdf2zh-next and produced checked monolingual and bilingual PDFs. These are useful regression checks. A string match can still miss a mistranslated negation, and one PDF cannot establish translation quality across documents.

## Decide what to test next

1. **Measure the final configuration.** Use representative PDF blocks with short and long inputs mixed together. Leave room for output at each length. Track time to first token, completion latency, queueing, errors and truncation under sustained and burst traffic. Review meaning, omissions and terminology before accepting a faster setting.
2. **Test recovery.** The test launcher stops both workers and the gateway when any child exits. Two replicas improve throughput, but this setup does not provide independent recovery. Measure the interruption from losing one worker and verify startup after a reboot before depending on it unattended.
3. **Tune once the bottleneck is visible.** Compare slot counts, batch sizes and CPU placement one change at a time. Revisit splitting if a real workload does not fit on one card or mixes requests that block one another for too long.

Use the short benchmark to choose a layout. Use the final deployment, real documents and failure tests to decide whether it is ready to rely on.
