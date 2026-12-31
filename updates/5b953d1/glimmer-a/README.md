# Glimmer-A · Scream-P100 update

- Long-run dates: **2026-12-31** (before) → **2026-12-31** (after)
- Before: [`462854e0f9a7c4a9f26f3bb06a3dff5788570164`](https://github.com/Megla123/Scream-P100/commit/462854e0f9a7c4a9f26f3bb06a3dff5788570164)
- After: [`5b953d15ad66ac1fa1f270327ddcd2a4b8ca741b`](https://github.com/Megla123/Scream-P100/commit/5b953d15ad66ac1fa1f270327ddcd2a4b8ca741b)
- Model ID: `muse-glimmer-1.5-abliterated`
- Configuration: Muse Glimmer 1.5 30B abliterated UD-Q4_K_XL, DFlash, 262,144-token context profile, P2P. Same weights and launch settings; the baseline is reused from the prior run.
- Benchmark: BetterBench `26.12.2.2` ([pinned revision](https://github.com/GGZ14/BetterBench/commit/fee1c8078f8c6ce1a90ad02a68e666a219a40a2f)). See [methodology](../../../METHODOLOGY.md).

## Scream-P100 upstream benchmark

[Upstream `bench/bench.py`](https://github.com/Megla123/Scream-P100/blob/8d4999e9860acabf9829afa1e2625f9d92425494/bench/bench.py), same [Strata corpus](https://github.com/Niko1221/Strata/commit/c62d5e3a15b40ea51c96aae9e8d36928965f53ab) on both builds. These are server-reported timings, separate from BetterBench.

| Workload | Before (tok/s) | After (tok/s) | Change |
|---|---:|---:|---:|
| Fresh decode | 74.56 | 91.72 | +23.0% |
| Python edit decode | 148.34 | 197.22 | +33.0% |
| Markdown edit decode | 134.73 | 170.29 | +26.4% |
| Long read | 467.536 | 468.451 | +0.2% |
| Long write | 59.0423 | 75.9763 | +28.7% |
| Medium read (6K chars) | 461 | 463 | +0.4% |
| Medium read (12K chars) | 468 | 472 | +0.9% |
| Medium read (18K chars) | 471 | 473 | +0.4% |
| Medium read (24K chars) | 457 | 458 | +0.2% |
| Medium read (36K chars) | 445 | 446 | +0.2% |
| Medium read (48K chars) | 427 | 428 | +0.2% |
| Medium read (72K chars) | 405 | 407 | +0.5% |

[Before JSON](before/scream-native.json) · [After JSON](after/scream-native.json)

## BetterBench

| Stage | Metric | Before tok/s | After tok/s | Δ |
|---|---|---:|---:|---:|
| long | Combined single-stream decode | 101.78 | 134.90 | +32.5% |
| quick | decode/code | 97.23 | 131.93 | +35.7% |
| quick | prefill/16000 | 489.10 | 487.78 | -0.3% |
| long | decode/chat | 101.34 | 124.71 | +23.1% |
| long | decode/code | 101.23 | 132.33 | +30.7% |
| long | decode/file_edit | 117.47 | 157.88 | +34.4% |
| long | decode/json | 106.62 | 143.94 | +35.0% |
| long | decode/math | 101.30 | 148.71 | +46.8% |
| long | decode/prose | 91.63 | 104.90 | +14.5% |
| long | decode/reasoning | 91.22 | 123.75 | +35.7% |
| long | decode/summarization | 116.81 | 173.40 | +48.4% |
| long | prefill/16000 | 488.31 | 487.50 | -0.2% |
| long | prefill/2000 | 467.13 | 467.13 | +0.0% |
| long | prefill/32000 | 477.66 | 478.41 | +0.2% |
| long | prefill/64000 | 454.28 | 454.96 | +0.1% |
| long | prefill/8000 | 487.12 | 489.00 | +0.4% |

These are before/after runs, not an interleaved paired A/B test. The 16K rows are BetterBench's **target**; see the HTML reports for actual prompt lengths.

| Build | Quick HTML | Longer HTML | Quick JSON | Longer JSON |
|---|---|---|---|---|
| Before | [Report](https://adude00.github.io/scream-p100-benchmarks/updates/5b953d1/glimmer-a/before/quick.html) | [Report](https://adude00.github.io/scream-p100-benchmarks/updates/5b953d1/glimmer-a/before/long.html) | [Data](before/quick.json) | [Data](before/long.json) |
| After | [Report](https://adude00.github.io/scream-p100-benchmarks/updates/5b953d1/glimmer-a/after/quick.html) | [Report](https://adude00.github.io/scream-p100-benchmarks/updates/5b953d1/glimmer-a/after/long.html) | [Data](after/quick.json) | [Data](after/long.json) |

HTML links use GitHub Pages. The standalone [before](before/) and [after](after/) files can also be downloaded and opened locally.
