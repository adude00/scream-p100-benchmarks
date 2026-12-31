# Scream-P100 update `5b953d1`

2026-12-31 · [`462854e`](https://github.com/Megla123/Scream-P100/commit/462854e0f9a7c4a9f26f3bb06a3dff5788570164) → [`5b953d1`](https://github.com/Megla123/Scream-P100/commit/5b953d15ad66ac1fa1f270327ddcd2a4b8ca741b). See the [project overview](../../README.md) for hardware and [methodology](../../METHODOLOGY.md) for test procedures.

These are the promoted configurations. Before/after speeds are in tokens/s. Upstream fresh decode is from the pinned Scream-P100 benchmark; BetterBench values come from the long test.

| Model | Scream-P100 fresh decode | BetterBench combined decode | BetterBench 16K-target prefill | BetterBench 4-request aggregate |
|---|---:|---:|---:|---:|
| [Glimmer-A](glimmer-a/README.md) | 74.56 → 91.72 (+23.0%) | 101.78 → 134.90 (+32.5%) | 488.31 → 487.50 (−0.2%) | Not tested |

Glimmer-A used the same abliterated weights, DFlash drafter, and 262,144-token context profile on both builds. Its saved baseline was reused. The new build passed chat and vision checks before promotion.
