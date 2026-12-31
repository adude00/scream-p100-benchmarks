# Glimmer-A baseline

- Run date: **2026-12-31**
- Engine commit: [`462854e0f9a7c4a9f26f3bb06a3dff5788570164`](https://github.com/Megla123/Scream-P100/commit/462854e0f9a7c4a9f26f3bb06a3dff5788570164)
- Model ID: `muse-glimmer-1.5-abliterated`
- Configuration: Muse Glimmer 1.5 30B abliterated UD-Q4_K_XL with DFlash, 262,144-token context profile, P2P.
- [Benchmark methodology](../../../METHODOLOGY.md)

## Scream-P100 upstream benchmark

[Upstream script](https://github.com/Megla123/Scream-P100/blob/8d4999e9860acabf9829afa1e2625f9d92425494/bench/bench.py) · [Timing JSON](scream-native.json)

| Workload | Speed (tok/s) |
|---|---:|
| Fresh decode | 74.56 |
| Python edit decode | 148.34 |
| Markdown edit decode | 134.73 |
| Long read | 467.536 |
| Long write | 59.0423 |
| Medium read (6K chars) | 461 |
| Medium read (12K chars) | 468 |
| Medium read (18K chars) | 471 |
| Medium read (24K chars) | 457 |
| Medium read (36K chars) | 445 |
| Medium read (48K chars) | 427 |
| Medium read (72K chars) | 405 |

## BetterBench

| Stage | Workload | Speed (tok/s) | Samples |
|---|---|---:|---:|
| quick | decode/code | 97.23 median | 5 |
| quick | prefill/16000 | 489.10 median | 3 |
| long | Combined single-stream decode | 101.78 weighted | — |
| long | decode/chat | 101.34 median | 5 |
| long | decode/code | 101.23 median | 5 |
| long | decode/file_edit | 117.47 median | 5 |
| long | decode/json | 106.62 median | 5 |
| long | decode/math | 101.30 median | 5 |
| long | decode/prose | 91.63 median | 5 |
| long | decode/reasoning | 91.22 median | 5 |
| long | decode/summarization | 116.81 median | 5 |
| long | prefill/16000 | 488.31 median | 8 |
| long | prefill/2000 | 467.13 median | 8 |
| long | prefill/32000 | 477.66 median | 8 |
| long | prefill/64000 | 454.28 median | 8 |
| long | prefill/8000 | 487.12 median | 8 |

| Stage | Interactive report | Timing JSON | Standalone HTML |
|---|---|---|---|
| Quick | [Open](https://adude00.github.io/scream-p100-benchmarks/baselines/462854e/glimmer-a/quick.html) | [JSON](quick.json) | [File](quick.html) |
| Longer | [Open](https://adude00.github.io/scream-p100-benchmarks/baselines/462854e/glimmer-a/long.html) | [JSON](long.json) | [File](long.html) |
