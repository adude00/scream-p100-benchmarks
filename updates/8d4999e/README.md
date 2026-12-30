# Scream-P100 update `8d4999e`

Run date: **2026-12-30**. These comparisons use baseline [`462854e0f9a7c4a9f26f3bb06a3dff5788570164`](https://github.com/Megla123/Scream-P100/commit/462854e0f9a7c4a9f26f3bb06a3dff5788570164) and candidate [`8d4999e9860acabf9829afa1e2625f9d92425494`](https://github.com/Megla123/Scream-P100/commit/8d4999e9860acabf9829afa1e2625f9d92425494). Hardware and test procedure are in the [project overview](../../README.md) and [methodology](../../METHODOLOGY.md).

All speeds are tokens/s from the **longer** BetterBench test. The model pages link to the quick checks, full tables, and before/after HTML and JSON reports.

| Model | Combined decode | 16K-target prefill | Four-request aggregate |
|---|---:|---:|---:|
| [Qwen4-35B-A3B](qwen4/) | 153.41 → 284.63 **(+85.5%)** | 1,834.18 → 1,836.62 (+0.1%) | 211.78 → 281.78 **(+33.1%)** |
| [Qwen4-35B-A3B Abliterated](qwen4-a/) | 154.89 → 276.11 **(+78.3%)** | 1,843.23 → 1,844.76 (+0.1%) | 207.95 → 278.44 **(+33.9%)** |
| [Mistral 5 Nano](mistral5-nano/) | 101.97 → 146.18 **(+43.3%)** | 1,425.34 → 1,480.25 (+3.9%) | Not tested |
| [Mistral 5 Nano Abliterated](mistral5-nano-a/) | 73.09 → 82.51 **(+12.9%)** | 1,396.03 → 1,457.23 (+4.4%) | Not tested |

Both Qwen4 variants used the upstream 404 Engine kernel settings in the candidate and completed 48/48 requests at every tested concurrency level on both builds. Mistral 5 Nano's candidate also enabled its MTP drafter; its 2K-target prefill result fell 7.3% even as longer prefill improved. These comparisons describe the deployed configurations, not the isolated effects of individual changes.

## Scream-P100 upstream benchmark backfill

Measured separately from BetterBench on the same before/after engine commits. Follow the links for the full upstream workload results.

| Model | Before fresh decode (tok/s) | After fresh decode (tok/s) |
|---|---:|---:|
| [qwen4](qwen4/#scream-p100-upstream-benchmark) | 150.77 | 228.7 |
| [qwen4-a](qwen4-a/#scream-p100-upstream-benchmark) | 153.03 | 236.87 |
| [mistral5-nano](mistral5-nano/#scream-p100-upstream-benchmark) | 98.14 | 116.56 |
| [mistral5-nano-a](mistral5-nano-a/#scream-p100-upstream-benchmark) | 72 | 75.13 |
