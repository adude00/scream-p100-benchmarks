# Qwen4-35B-A3B Abliterated · Scream-P100 update

- Long-run dates: **2026-12-30** (before) → **2027-01-01** (after)
- Before: [`8d4999e9860acabf9829afa1e2625f9d92425494`](https://github.com/Megla123/Scream-P100/commit/8d4999e9860acabf9829afa1e2625f9d92425494)
- After: [`b2d90c00b2b01b5601c9061bd548e28d989e1902`](https://github.com/Megla123/Scream-P100/commit/b2d90c00b2b01b5601c9061bd548e28d989e1902)
- Model ID: `qwen4-35b-a3b-ud-q4_k_xl-abliterated`
- Configuration: Same SC117 abliterated UD-Q4_K_XL weights, 786,432-token limit, and four-chat memory tiers. Candidate uses the upstream P100 four-chat performance settings (lookup 7 → 4, added Q4E_ON kernels, dynamic drafting and batch controls). The Strata adapter and CPU vision backend are unchanged. The saved 8d4999e baseline uses NVIDIA 580.196.07; the candidate uses 580.196.11.
- Benchmark: BetterBench `26.12.2.2` ([pinned revision](https://github.com/GGZ14/BetterBench/commit/fee1c8078f8c6ce1a90ad02a68e666a219a40a2f)). See [methodology](../../../METHODOLOGY.md).

**Manual promotion:** Qwen4-A did not pass the automatic performance gate. Long-test chat decode dropped **15.7%** and code decode dropped **1.6%**. Combined decode was essentially unchanged, with improvements in 16K prefill and four-chat throughput. The tested build was promoted after production chat and vision checks; no benchmarks were rerun.

## Scream-P100 upstream benchmark

[Upstream `bench/bench.py`](https://github.com/Megla123/Scream-P100/blob/8d4999e9860acabf9829afa1e2625f9d92425494/bench/bench.py), same [Strata corpus](https://github.com/Niko1221/Strata/commit/c62d5e3a15b40ea51c96aae9e8d36928965f53ab) on both builds. These are server-reported timings, separate from BetterBench.

| Workload | Before (tok/s) | After (tok/s) | Change |
|---|---:|---:|---:|
| Fresh decode | 236.87 | 243.59 | +2.8% |
| Python edit decode | 370.15 | 433.5 | +17.1% |
| Markdown edit decode | 369.3 | 440.85 | +19.4% |
| Long read | 1687.3 | 2155.6 | +27.8% |
| Long write | 208.1 | 237.1 | +13.9% |
| Medium read (6K chars) | 1390 | 2062 | +48.3% |
| Medium read (12K chars) | 1556 | 2097 | +34.8% |
| Medium read (18K chars) | 1609 | 2069 | +28.6% |
| Medium read (24K chars) | 1647 | 2095 | +27.2% |
| Medium read (36K chars) | 1705 | 2112 | +23.9% |
| Medium read (48K chars) | 1729 | 2103 | +21.6% |
| Medium read (72K chars) | 1704 | 2033 | +19.3% |

[Before JSON](before/scream-native.json) · [After JSON](after/scream-native.json)

## BetterBench

| Stage | Metric | Before tok/s | After tok/s | Δ |
|---|---|---:|---:|---:|
| long | Combined single-stream decode | 276.11 | 276.27 | +0.1% |
| long | concurrency/1 aggregate (48/48 → 48/48 successful) | 249.06 | 252.49 | +1.4% |
| long | concurrency/2 aggregate (48/48 → 48/48 successful) | 236.13 | 286.27 | +21.2% |
| long | concurrency/4 aggregate (48/48 → 48/48 successful) | 278.44 | 325.69 | +17.0% |
| long | decode/chat | 251.28 | 211.81 | -15.7% |
| long | decode/code | 276.02 | 271.57 | -1.6% |
| long | decode/file_edit | 299.85 | 320.07 | +6.7% |
| long | decode/json | 315.59 | 342.43 | +8.5% |
| long | decode/math | 318.48 | 332.65 | +4.4% |
| long | decode/prose | 223.65 | 210.48 | -5.9% |
| long | decode/reasoning | 271.94 | 260.45 | -4.2% |
| long | decode/summarization | 280.51 | 277.66 | -1.0% |
| long | prefill/16000 | 1844.76 | 2207.18 | +19.6% |
| long | prefill/2000 | 1810.89 | 2068.26 | +14.2% |
| long | prefill/32000 | 1833.62 | 2204.88 | +20.2% |
| long | prefill/64000 | 1828.48 | 2198.49 | +20.2% |
| long | prefill/8000 | 1843.34 | 2181.97 | +18.4% |

These are before/after runs, not an interleaved paired A/B test. The 16K rows are BetterBench's **target**; see the HTML reports for actual prompt lengths.

| Build | BetterBench long report | Timing JSON |
|---|---|---|
| Before | [Report](https://adude00.github.io/scream-p100-benchmarks/updates/b2d90c0/qwen4-a/before/long.html) | [Data](before/long.json) |
| After | [Report](https://adude00.github.io/scream-p100-benchmarks/updates/b2d90c0/qwen4-a/after/long.html) | [Data](after/long.json) |

HTML links use GitHub Pages. The standalone [before](before/) and [after](after/) files can also be downloaded and opened locally.
