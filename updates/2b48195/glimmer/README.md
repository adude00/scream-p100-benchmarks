# Glimmer · Scream-P100 update

- Long-run dates: **2026-12-30** (before) → **2027-01-01** (after)
- Before: [`462854e0f9a7c4a9f26f3bb06a3dff5788570164`](https://github.com/Megla123/Scream-P100/commit/462854e0f9a7c4a9f26f3bb06a3dff5788570164)
- After: [`2b48195e86f40ee86df9f6cf2531ba11b91c6e05`](https://github.com/Megla123/Scream-P100/commit/2b48195e86f40ee86df9f6cf2531ba11b91c6e05)
- Model ID: `muse-glimmer-1.5`
- Configuration: Muse Glimmer 1.5 30B INT4 Q4_K, DFlash 2, 262,144-token context profile, P2P. Same weights and launch settings; the 462854e baseline is reused. Driver 580.196.07 on the baseline, 580.196.11 on the candidate.
- Benchmark: BetterBench `26.12.2.2` ([pinned revision](https://github.com/GGZ14/BetterBench/commit/fee1c8078f8c6ce1a90ad02a68e666a219a40a2f)). See [methodology](../../../METHODOLOGY.md).

## Scream-P100 upstream benchmark

[Upstream `bench/bench.py`](https://github.com/Megla123/Scream-P100/blob/8d4999e9860acabf9829afa1e2625f9d92425494/bench/bench.py), same [Strata corpus](https://github.com/Niko1221/Strata/commit/c62d5e3a15b40ea51c96aae9e8d36928965f53ab) on both builds. These are server-reported timings, separate from BetterBench.

| Workload | Before (tok/s) | After (tok/s) | Change |
|---|---:|---:|---:|
| Fresh decode | 73.8 | 89.73 | +21.6% |
| Python edit decode | 157.3 | 207.5 | +31.9% |
| Markdown edit decode | 144.88 | 193.45 | +33.5% |
| Long read | 468.137 | 471.838 | +0.8% |
| Long write | 56.5083 | 70.7339 | +25.2% |
| Medium read (6K chars) | 461 | 469 | +1.7% |
| Medium read (12K chars) | 468 | 479 | +2.4% |
| Medium read (18K chars) | 471 | 478 | +1.5% |
| Medium read (24K chars) | 457 | 464 | +1.5% |
| Medium read (36K chars) | 444 | 449 | +1.1% |
| Medium read (48K chars) | 428 | 432 | +0.9% |
| Medium read (72K chars) | 406 | 409 | +0.7% |

[Before JSON](before/scream-native.json) · [After JSON](after/scream-native.json)

## BetterBench

| Stage | Metric | Before tok/s | After tok/s | Δ |
|---|---|---:|---:|---:|
| long | Combined single-stream decode | 102.83 | 140.06 | +36.2% |
| long | decode/chat | 100.93 | 143.40 | +42.1% |
| long | decode/code | 105.68 | 130.53 | +23.5% |
| long | decode/file_edit | 121.73 | 166.21 | +36.5% |
| long | decode/json | 105.74 | 152.32 | +44.0% |
| long | decode/math | 112.17 | 147.07 | +31.1% |
| long | decode/prose | 87.16 | 116.44 | +33.6% |
| long | decode/reasoning | 92.58 | 134.76 | +45.6% |
| long | decode/summarization | 115.04 | 170.16 | +47.9% |
| long | prefill/16000 | 489.42 | 492.81 | +0.7% |
| long | prefill/2000 | 464.42 | 472.84 | +1.8% |
| long | prefill/32000 | 477.15 | 481.64 | +0.9% |
| long | prefill/64000 | 454.71 | 458.39 | +0.8% |
| long | prefill/8000 | 487.29 | 494.75 | +1.5% |

These are before/after runs, not an interleaved paired A/B test. The 16K rows are BetterBench's **target**; see the HTML reports for actual prompt lengths.

| Build | BetterBench long report | Timing JSON |
|---|---|---|
| Before | [Report](https://adude00.github.io/scream-p100-benchmarks/updates/2b48195/glimmer/before/long.html) | [Data](before/long.json) |
| After | [Report](https://adude00.github.io/scream-p100-benchmarks/updates/2b48195/glimmer/after/long.html) | [Data](after/long.json) |

HTML links use GitHub Pages. The standalone [before](before/) and [after](after/) files can also be downloaded and opened locally.
