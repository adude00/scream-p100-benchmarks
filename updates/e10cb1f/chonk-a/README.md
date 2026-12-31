# Chonk-A · replacement for Nano-A

- Long-run dates: **2026-12-30** (before) → **2026-12-31** (after)
- Before: [`8d4999e9860acabf9829afa1e2625f9d92425494`](https://github.com/Megla123/Scream-P100/commit/8d4999e9860acabf9829afa1e2625f9d92425494)
- After: [`e10cb1f6f5f4fc1752d6764265d5e707c5ef7f0c`](https://github.com/Megla123/Scream-P100/commit/e10cb1f6f5f4fc1752d6764265d5e707c5ef7f0c)
- Model ID: `mistral5-nano-abliterated` → `chonk-a`
- Comparison: whole deployment replacement, not a kernel-only or weight-only comparison.
- Configuration: Simplepotat UD-Q4_K_XL (MXFP4 routed experts and Q8_0 dense weights), stock MTP sidecar, two CPU expert workers per GPU, and 262,144-token context. The prior Nano-A used OBLITERATUS MXFP4 experts and BF16 dense weights with MTP and CPU expert offload off.
- Benchmark: BetterBench `26.12.2.2` ([pinned revision](https://github.com/GGZ14/BetterBench/commit/fee1c8078f8c6ce1a90ad02a68e666a219a40a2f)). See [methodology](../../../METHODOLOGY.md).

The `mistral5-a` service selector is unchanged; its model ID is now `chonk-a`. The old OBLITERATUS weight files were retired after the new production service passed chat and vision checks. [Simplepotat weight source](https://huggingface.co/Simplepotat/NemoChonk-Nano-95B-A7B-Preview-abliterated-GGUF/tree/b040cd268d72445ea2c600bbaf8302509019ba54/UD-Q4_K_XL).

On the same Chonk-A build, turning on stock MTP raised BetterBench long combined decode from **132.10 to 164.99 tok/s (+24.9%)**. The stock head accepted **11,603 of 17,385 drafts (66.7%)**. The tables below compare the retired Nano-A deployment with the new Chonk-A deployment.

## Scream-P100 upstream benchmark

[Upstream `bench/bench.py`](https://github.com/Megla123/Scream-P100/blob/8d4999e9860acabf9829afa1e2625f9d92425494/bench/bench.py), same [Strata corpus](https://github.com/Niko1221/Strata/commit/c62d5e3a15b40ea51c96aae9e8d36928965f53ab) on both builds. These are server-reported timings, separate from BetterBench.

| Workload | Before (tok/s) | After (tok/s) | Change |
|---|---:|---:|---:|
| Fresh decode | 75.13 | 131.75 | +75.4% |
| Python edit decode | 113.47 | 199.74 | +76.0% |
| Markdown edit decode | 97.14 | 202.99 | +109.0% |
| Long read | 1616.05 | 1679.21 | +3.9% |
| Long write | 61.8314 | 101.374 | +64.0% |
| Medium read (6K chars) | 809 | 906 | +12.0% |
| Medium read (12K chars) | 930 | 992 | +6.7% |
| Medium read (18K chars) | 1011 | 1067 | +5.5% |
| Medium read (24K chars) | 1179 | 1222 | +3.6% |
| Medium read (36K chars) | 1317 | 1378 | +4.6% |
| Medium read (48K chars) | 1494 | 1531 | +2.5% |
| Medium read (72K chars) | 1678 | 1692 | +0.8% |

[Before JSON](before/scream-native.json) · [After JSON](after/scream-native.json)

## BetterBench

| Stage | Metric | Before tok/s | After tok/s | Δ |
|---|---|---:|---:|---:|
| long | Combined single-stream decode | 82.51 | 164.99 | +100.0% |
| long | decode/chat | 79.54 | 134.97 | +69.7% |
| long | decode/code | 79.93 | 161.90 | +102.6% |
| long | decode/file_edit | 85.59 | 183.19 | +114.0% |
| long | decode/json | 83.24 | 177.69 | +113.5% |
| long | decode/math | 81.35 | 175.08 | +115.2% |
| long | decode/prose | 84.45 | 153.80 | +82.1% |
| long | decode/reasoning | 80.64 | 153.77 | +90.7% |
| long | decode/summarization | 86.92 | 176.28 | +102.8% |
| long | prefill/16000 | 1457.23 | 1481.40 | +1.7% |
| long | prefill/2000 | 954.05 | 1104.10 | +15.7% |
| long | prefill/32000 | 1799.84 | 1809.37 | +0.5% |
| long | prefill/64000 | 1781.29 | 1795.56 | +0.8% |
| long | prefill/8000 | 1266.62 | 1331.61 | +5.1% |

These are before/after runs, not an interleaved paired A/B test. The 16K rows are BetterBench's **target**; see the HTML reports for actual prompt lengths.

| Build | BetterBench long report | Timing JSON |
|---|---|---|
| Before | [Report](https://adude00.github.io/scream-p100-benchmarks/updates/e10cb1f/chonk-a/before/long.html) | [Data](before/long.json) |
| After | [Report](https://adude00.github.io/scream-p100-benchmarks/updates/e10cb1f/chonk-a/after/long.html) | [Data](after/long.json) |

HTML links use GitHub Pages. The standalone [before](before/) and [after](after/) files can also be downloaded and opened locally.
