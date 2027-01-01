# Scream-P100 update `b2d90c0`

2027-01-01 · [`8d4999e`](https://github.com/Megla123/Scream-P100/commit/8d4999e9860acabf9829afa1e2625f9d92425494) → [`b2d90c0`](https://github.com/Megla123/Scream-P100/commit/b2d90c00b2b01b5601c9061bd548e28d989e1902). See the [project overview](../../README.md) for hardware and [methodology](../../METHODOLOGY.md) for test procedures.

Before/after speeds are in tokens/s. Upstream fresh decode is from the pinned Scream-P100 benchmark; BetterBench values come from the long test.

| Model | Scream-P100 fresh decode | BetterBench combined decode | BetterBench 16K-target prefill | BetterBench 4-request aggregate |
|---|---:|---:|---:|---:|
| [Qwen4-35B-A3B](qwen4/README.md) | 228.70 → 254.91 (+11.5%) | 284.63 → 304.48 (+7.0%) | 1,836.62 → 2,207.33 (+20.2%) | 281.78 → 339.89 (+20.6%) |
| [Qwen4-A](qwen4-a/README.md) | 236.87 → 243.59 (+2.8%) | 276.11 → 276.27 (+0.1%) | 1,844.76 → 2,207.18 (+19.6%) | 278.44 → 325.69 (+17.0%) |

Standard Qwen4 was promoted with the updated P100 performance settings. The weights, 768K context limit, four-chat memory tiers, Strata adapter and CPU vision backend stayed the same. All 48 requests completed at each measured concurrency level. Chat and summarization decode dipped by about 3%; the update passed the no-material-regression gate and production chat and vision checks.

**Qwen4-A was manually promoted.** Its combined decode was essentially flat, and gains in prefill and four-chat throughput came with a **15.7% drop in chat decode** and a **1.6% drop in code decode**. It did not pass the automatic performance gate; production chat and vision checks passed before the manual promotion.

**Elapsed time:** about **43 minutes** for the maintenance window, including compilation, testing both profiles, service switches, smoke tests and restoration of the original active model. Standard Qwen4 took **34 seconds** for quick validation and **12 minutes 49 seconds** for the long and native tests. Qwen4-A took **34 seconds** and **13 minutes 4 seconds**, respectively. The later manual promotion reused those results and took about **1 minute 50 seconds**, including production smoke checks and restoration. Saved baselines were reused, not rerun.
