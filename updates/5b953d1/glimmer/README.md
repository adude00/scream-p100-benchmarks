# Glimmer · Scream-P100 update

- Long-run dates: **2026-12-30** (before) → **2026-12-31** (after)
- Before: [`462854e0f9a7c4a9f26f3bb06a3dff5788570164`](https://github.com/Megla123/Scream-P100/commit/462854e0f9a7c4a9f26f3bb06a3dff5788570164)
- After: [`5b953d15ad66ac1fa1f270327ddcd2a4b8ca741b`](https://github.com/Megla123/Scream-P100/commit/5b953d15ad66ac1fa1f270327ddcd2a4b8ca741b)
- Model ID: `muse-glimmer-1.5`
- Configuration: Muse Glimmer 1.5 30B INT4 Q4_K, DFlash, 262,144-token context profile, P2P. Same weights and launch settings; the baseline is reused from the prior run.
- Benchmark: BetterBench `26.12.2.2` ([pinned revision](https://github.com/GGZ14/BetterBench/commit/fee1c8078f8c6ce1a90ad02a68e666a219a40a2f)). See [methodology](../../../METHODOLOGY.md).

## Scream-P100 upstream benchmark

[Upstream `bench/bench.py`](https://github.com/Megla123/Scream-P100/blob/8d4999e9860acabf9829afa1e2625f9d92425494/bench/bench.py), same [Strata corpus](https://github.com/Niko1221/Strata/commit/c62d5e3a15b40ea51c96aae9e8d36928965f53ab) on both builds. These are server-reported timings, separate from BetterBench.

| Workload | Before (tok/s) | After (tok/s) | Change |
|---|---:|---:|---:|
| Fresh decode | 73.8 | 90.57 | +22.7% |
| Python edit decode | 157.3 | 202.34 | +28.6% |
| Markdown edit decode | 144.88 | 189.81 | +31.0% |
| Long read | 468.137 | 468.078 | -0.0% |
| Long write | 56.5083 | 72.59 | +28.5% |
| Medium read (6K chars) | 461 | 461 | +0.0% |
| Medium read (12K chars) | 468 | 471 | +0.6% |
| Medium read (18K chars) | 471 | 473 | +0.4% |
| Medium read (24K chars) | 457 | 458 | +0.2% |
| Medium read (36K chars) | 444 | 446 | +0.5% |
| Medium read (48K chars) | 428 | 428 | +0.0% |
| Medium read (72K chars) | 406 | 406 | +0.0% |

[Before JSON](before/scream-native.json) · [After JSON](after/scream-native.json)

## BetterBench

| Stage | Metric | Before tok/s | After tok/s | Δ |
|---|---|---:|---:|---:|
| long | Combined single-stream decode | 102.83 | 134.02 | +30.3% |
| quick | decode/code | 92.99 | 134.96 | +45.1% |
| quick | prefill/16000 | 488.31 | 487.69 | -0.1% |
| long | decode/chat | 100.93 | 145.23 | +43.9% |
| long | decode/code | 105.68 | 127.87 | +21.0% |
| long | decode/file_edit | 121.73 | 145.90 | +19.9% |
| long | decode/json | 105.74 | 138.76 | +31.2% |
| long | decode/math | 112.17 | 137.89 | +22.9% |
| long | decode/prose | 87.16 | 114.74 | +31.7% |
| long | decode/reasoning | 92.58 | 127.72 | +38.0% |
| long | decode/summarization | 115.04 | 174.96 | +52.1% |
| long | prefill/16000 | 489.42 | 488.26 | -0.2% |
| long | prefill/2000 | 464.42 | 470.71 | +1.4% |
| long | prefill/32000 | 477.15 | 477.78 | +0.1% |
| long | prefill/64000 | 454.71 | 454.73 | +0.0% |
| long | prefill/8000 | 487.29 | 490.43 | +0.6% |

These are before/after runs, not an interleaved paired A/B test. The 16K rows are BetterBench's **target**; see the HTML reports for actual prompt lengths.

| Build | Quick HTML | Longer HTML | Quick JSON | Longer JSON |
|---|---|---|---|---|
| Before | [Report](https://adude00.github.io/scream-p100-benchmarks/updates/5b953d1/glimmer/before/quick.html) | [Report](https://adude00.github.io/scream-p100-benchmarks/updates/5b953d1/glimmer/before/long.html) | [Data](before/quick.json) | [Data](before/long.json) |
| After | [Report](https://adude00.github.io/scream-p100-benchmarks/updates/5b953d1/glimmer/after/quick.html) | [Report](https://adude00.github.io/scream-p100-benchmarks/updates/5b953d1/glimmer/after/long.html) | [Data](after/quick.json) | [Data](after/long.json) |

HTML links use GitHub Pages. The standalone [before](before/) and [after](after/) files can also be downloaded and opened locally.
