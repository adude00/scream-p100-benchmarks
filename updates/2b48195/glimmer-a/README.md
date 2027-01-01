# Glimmer-A · Scream-P100 update

- Long-run dates: **2026-12-31** (before) → **2027-01-01** (after)
- Before: [`462854e0f9a7c4a9f26f3bb06a3dff5788570164`](https://github.com/Megla123/Scream-P100/commit/462854e0f9a7c4a9f26f3bb06a3dff5788570164)
- After: [`2b48195e86f40ee86df9f6cf2531ba11b91c6e05`](https://github.com/Megla123/Scream-P100/commit/2b48195e86f40ee86df9f6cf2531ba11b91c6e05)
- Model ID: `muse-glimmer-1.5-abliterated`
- Configuration: Muse Glimmer 1.5 30B abliterated UD-Q4_K_XL, DFlash 2, 262,144-token context profile, P2P. Same weights and launch settings; the 462854e baseline is reused. Driver 580.196.07 on the baseline, 580.196.11 on the candidate.
- Benchmark: BetterBench `26.12.2.2` ([pinned revision](https://github.com/GGZ14/BetterBench/commit/fee1c8078f8c6ce1a90ad02a68e666a219a40a2f)). See [methodology](../../../METHODOLOGY.md).

## Scream-P100 upstream benchmark

[Upstream `bench/bench.py`](https://github.com/Megla123/Scream-P100/blob/8d4999e9860acabf9829afa1e2625f9d92425494/bench/bench.py), same [Strata corpus](https://github.com/Niko1221/Strata/commit/c62d5e3a15b40ea51c96aae9e8d36928965f53ab) on both builds. These are server-reported timings, separate from BetterBench.

| Workload | Before (tok/s) | After (tok/s) | Change |
|---|---:|---:|---:|
| Fresh decode | 74.56 | 87.69 | +17.6% |
| Python edit decode | 148.34 | 182.76 | +23.2% |
| Markdown edit decode | 134.73 | 170.42 | +26.5% |
| Long read | 467.536 | 470.503 | +0.6% |
| Long write | 59.0423 | 73.244 | +24.1% |
| Medium read (6K chars) | 461 | 469 | +1.7% |
| Medium read (12K chars) | 468 | 477 | +1.9% |
| Medium read (18K chars) | 471 | 478 | +1.5% |
| Medium read (24K chars) | 457 | 463 | +1.3% |
| Medium read (36K chars) | 445 | 449 | +0.9% |
| Medium read (48K chars) | 427 | 431 | +0.9% |
| Medium read (72K chars) | 405 | 409 | +1.0% |

[Before JSON](before/scream-native.json) · [After JSON](after/scream-native.json)

## BetterBench

| Stage | Metric | Before tok/s | After tok/s | Δ |
|---|---|---:|---:|---:|
| long | Combined single-stream decode | 101.78 | 130.77 | +28.5% |
| long | decode/chat | 101.34 | 130.05 | +28.3% |
| long | decode/code | 101.23 | 129.16 | +27.6% |
| long | decode/file_edit | 117.47 | 155.27 | +32.2% |
| long | decode/json | 106.62 | 137.52 | +29.0% |
| long | decode/math | 101.30 | 130.08 | +28.4% |
| long | decode/prose | 91.63 | 110.42 | +20.5% |
| long | decode/reasoning | 91.22 | 127.01 | +39.2% |
| long | decode/summarization | 116.81 | 139.05 | +19.0% |
| long | prefill/16000 | 488.31 | 491.39 | +0.6% |
| long | prefill/2000 | 467.13 | 475.47 | +1.8% |
| long | prefill/32000 | 477.66 | 480.95 | +0.7% |
| long | prefill/64000 | 454.28 | 457.61 | +0.7% |
| long | prefill/8000 | 487.12 | 494.70 | +1.6% |

These are before/after runs, not an interleaved paired A/B test. The 16K rows are BetterBench's **target**; see the HTML reports for actual prompt lengths.

| Build | BetterBench long report | Timing JSON |
|---|---|---|
| Before | [Report](https://adude00.github.io/scream-p100-benchmarks/updates/2b48195/glimmer-a/before/long.html) | [Data](before/long.json) |
| After | [Report](https://adude00.github.io/scream-p100-benchmarks/updates/2b48195/glimmer-a/after/long.html) | [Data](after/long.json) |

HTML links use GitHub Pages. The standalone [before](before/) and [after](after/) files can also be downloaded and opened locally.
