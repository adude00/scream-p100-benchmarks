# QFN · ESP on · Q8_0 Engram baseline

- Run date: **2026-12-31**
- Engine commit: [`462854e0f9a7c4a9f26f3bb06a3dff5788570164`](https://github.com/Megla123/Scream-P100/commit/462854e0f9a7c4a9f26f3bb06a3dff5788570164)
- Model ID: `qwen3.8-flash-next-iq3_s-ple-q8`
- Configuration: Qwen3.8 Flash-Next 125B IQ3_S, MTP enabled, 262,144-token context profile, batch 2, host exchange (not P2P), CPU expert RAM. Experimental Q8_0 Engram table; experimental speed projection enabled.
- [Benchmark methodology](../../../METHODOLOGY.md)

## Scream-P100 upstream benchmark

[Upstream script](https://github.com/Megla123/Scream-P100/blob/8d4999e9860acabf9829afa1e2625f9d92425494/bench/bench.py) · [Timing JSON](scream-native.json)

| Workload | Speed (tok/s) |
|---|---:|
| Fresh decode | 54.85 |
| Python edit decode | 64.7 |
| Markdown edit decode | 70.85 |
| Long read | 928.6 |
| Long write | 52.7 |
| Medium read (6K chars) | 525 |
| Medium read (12K chars) | 718 |
| Medium read (18K chars) | 833 |
| Medium read (24K chars) | 718 |
| Medium read (36K chars) | 921 |
| Medium read (48K chars) | 814 |
| Medium read (72K chars) | 894 |

## BetterBench

| Stage | Workload | Speed (tok/s) | Samples |
|---|---|---:|---:|
| quick | decode/code | 48.09 median | 5 |
| quick | prefill/16000 | 961.71 median | 3 |
| long | Combined single-stream decode | 49.92 weighted | — |
| long | decode/chat | 49.35 median | 5 |
| long | decode/code | 50.34 median | 5 |
| long | decode/file_edit | 48.08 median | 5 |
| long | decode/json | 48.65 median | 5 |
| long | decode/math | 43.18 median | 5 |
| long | decode/prose | 51.07 median | 5 |
| long | decode/reasoning | 49.81 median | 5 |
| long | decode/summarization | 50.89 median | 5 |
| long | prefill/16000 | 987.95 median | 8 |
| long | prefill/2000 | 432.89 median | 8 |
| long | prefill/32000 | 1,005.88 median | 8 |
| long | prefill/64000 | 1,018.32 median | 8 |
| long | prefill/8000 | 922.41 median | 8 |

| Stage | Interactive report | Timing JSON | Standalone HTML |
|---|---|---|---|
| Quick | [Open](https://adude00.github.io/scream-p100-benchmarks/baselines/462854e/qfn-ple-q8/quick.html) | [JSON](quick.json) | [File](quick.html) |
| Longer | [Open](https://adude00.github.io/scream-p100-benchmarks/baselines/462854e/qfn-ple-q8/long.html) | [JSON](long.json) | [File](long.html) |
