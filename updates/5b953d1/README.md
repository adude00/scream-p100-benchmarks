# Scream-P100 update `5b953d1` (archived)

This interim Glimmer build was skipped as the stable release after the [Glimmer-A tool-name issue (#150)](https://github.com/Megla123/Scream-P100/issues/150). See the [replacement `462854e` → `2b48195` comparison](../2b48195/README.md).

2026-12-31 · [`462854e`](https://github.com/Megla123/Scream-P100/commit/462854e0f9a7c4a9f26f3bb06a3dff5788570164) → [`5b953d1`](https://github.com/Megla123/Scream-P100/commit/5b953d15ad66ac1fa1f270327ddcd2a4b8ca741b). See the [project overview](../../README.md) for hardware and [methodology](../../METHODOLOGY.md) for test procedures.

These are the promoted configurations. Before/after speeds are in tokens/s. Upstream fresh decode is from the pinned Scream-P100 benchmark; BetterBench values come from the long test.

| Model | Scream-P100 fresh decode | BetterBench combined decode | BetterBench 16K-target prefill | BetterBench 4-request aggregate |
|---|---:|---:|---:|---:|
| [Glimmer](glimmer/README.md) | 73.80 → 90.57 (+22.7%) | 102.83 → 134.02 (+30.3%) | 489.42 → 488.26 (−0.2%) | Not tested |
| [Glimmer-A](glimmer-a/README.md) | 74.56 → 91.72 (+23.0%) | 101.78 → 134.90 (+32.5%) | 488.31 → 487.50 (−0.2%) | Not tested |

For each variant, the weights, DFlash drafter, and 262,144-token context profile were unchanged, and the saved baseline was reused. Both new builds passed chat and vision checks before promotion.
