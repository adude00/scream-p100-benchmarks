# QFN · ESP on · normal Engram baseline

- Run date: **2026-12-31**
- Engine commit: [`462854e0f9a7c4a9f26f3bb06a3dff5788570164`](https://github.com/Megla123/Scream-P100/commit/462854e0f9a7c4a9f26f3bb06a3dff5788570164)
- Model ID: `qwen3.8-flash-next-iq3_s`
- Configuration: Qwen3.8 Flash-Next 125B IQ3_S, MTP enabled, 262,144-token context profile, batch 2, host exchange (not P2P), CPU expert RAM. Normal Engram table; experimental speed projection enabled (deployed profile).
- [Benchmark methodology](../../../METHODOLOGY.md)

## Scream-P100 upstream benchmark

[Upstream script](https://github.com/Megla123/Scream-P100/blob/8d4999e9860acabf9829afa1e2625f9d92425494/bench/bench.py) · [Timing JSON](scream-native.json)

| Workload | Speed (tok/s) |
|---|---:|
| Fresh decode | 55.58 |
| Python edit decode | 64.75 |
| Markdown edit decode | 70.75 |
| Long read | 939.5 |
| Long write | 52 |
| Medium read (6K chars) | 528 |
| Medium read (12K chars) | 723 |
| Medium read (18K chars) | 841 |
| Medium read (24K chars) | 724 |
| Medium read (36K chars) | 928 |
| Medium read (48K chars) | 822 |
| Medium read (72K chars) | 903 |

## BetterBench

| Stage | Workload | Speed (tok/s) | Samples |
|---|---|---:|---:|
| quick | decode/code | 51.72 median | 5 |
| quick | prefill/16000 | 969.28 median | 3 |
| long | Combined single-stream decode | 49.28 weighted | — |
| long | decode/chat | 52.03 median | 5 |
| long | decode/code | 49.16 median | 5 |
| long | decode/file_edit | 49.57 median | 5 |
| long | decode/json | 47.83 median | 5 |
| long | decode/math | 46.58 median | 5 |
| long | decode/prose | 51.60 median | 5 |
| long | decode/reasoning | 49.87 median | 5 |
| long | decode/summarization | 46.85 median | 5 |
| long | prefill/16000 | 992.15 median | 8 |
| long | prefill/2000 | 436.45 median | 8 |
| long | prefill/32000 | 1,009.88 median | 8 |
| long | prefill/64000 | 1,018.82 median | 8 |
| long | prefill/8000 | 929.61 median | 8 |

| Stage | Interactive report | Timing JSON | Standalone HTML |
|---|---|---|---|
| Quick | [Open](https://adude00.github.io/scream-p100-benchmarks/baselines/462854e/qfn/quick.html) | [JSON](quick.json) | [File](quick.html) |
| Longer | [Open](https://adude00.github.io/scream-p100-benchmarks/baselines/462854e/qfn/long.html) | [JSON](long.json) | [File](long.html) |
