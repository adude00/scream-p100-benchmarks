# Scream-P100 update `2b48195`

2027-01-01 · [`462854e`](https://github.com/Megla123/Scream-P100/commit/462854e0f9a7c4a9f26f3bb06a3dff5788570164) → [`2b48195`](https://github.com/Megla123/Scream-P100/commit/2b48195e86f40ee86df9f6cf2531ba11b91c6e05). See the [project overview](../../README.md) for hardware and [methodology](../../METHODOLOGY.md) for test procedures.

`5b953d1` was skipped as the stable Glimmer release because of the [Glimmer-A tool-name issue (#150)](https://github.com/Megla123/Scream-P100/issues/150). The corrected `2b48195` server was verified on the original reproducer before the full `2b48195` build was benchmarked and promoted.

Before/after speeds are in tokens/s. Upstream fresh decode is from the pinned Scream-P100 benchmark; BetterBench values come from the long test.

| Model | Scream-P100 fresh decode | BetterBench combined decode | BetterBench 16K-target prefill | BetterBench 4-request aggregate |
|---|---:|---:|---:|---:|
| [Glimmer](glimmer/README.md) | 73.80 → 89.73 (+21.6%) | 102.83 → 140.06 (+36.2%) | 489.42 → 492.81 (+0.7%) | Not tested |
| [Glimmer-A](glimmer-a/README.md) | 74.56 → 87.69 (+17.6%) | 101.78 → 130.77 (+28.5%) | 488.31 → 491.39 (+0.6%) | Not tested |

**Elapsed time:** about **1 hour 31 minutes** for both variants (17:38–19:09 CET), including compilation, service switches, and smoke tests. Each candidate long test took about 40 minutes and each quick validation about 2 minutes. Neither baseline was rerun.

Both comparisons reuse the saved `462854e` baselines. Weights, drafter and context stayed the same per variant. The NVIDIA driver was `580.196.07` for the baselines and `580.196.11` for the candidate. Both promoted variants passed chat, vision and tool-call smoke checks.
