# Full Nano-A MTP comparison

| Stage | Metric | MTP off (tok/s) | MTP on (tok/s) | Δ |
|---|---|---:|---:|---:|
| quick | decode/code | 77.72 | 88.67 | +14.1% |
| quick | prefill/16000 | 1461.02 | 1441.55 | -1.3% |
| long | decode/chat | 79.05 | 79.91 | +1.1% |
| long | decode/code | 77.41 | 87.70 | +13.3% |
| long | decode/file_edit | 91.48 | 96.62 | +5.6% |
| long | decode/json | 82.25 | 90.38 | +9.9% |
| long | decode/math | 79.30 | 96.52 | +21.7% |
| long | decode/prose | 87.32 | 94.89 | +8.7% |
| long | decode/reasoning | 81.43 | 93.13 | +14.4% |
| long | decode/summarization | 88.04 | 94.48 | +7.3% |
| long | prefill/16000 | 1454.14 | 1437.78 | -1.1% |
| long | prefill/2000 | 958.32 | 870.35 | -9.2% |
| long | prefill/32000 | 1795.34 | 1779.26 | -0.9% |
| long | prefill/64000 | 1778.04 | 1769.88 | -0.5% |
| long | prefill/8000 | 1256.34 | 1234.72 | -1.7% |

Sequential runs; deltas are descriptive, not statistical significance.

Stock head accepted **11,461/15,651 drafts (73.2%)** across logged requests.

BetterBench combined single-stream decode: **82.90 → 91.84 tok/s (+10.8%)**.

## Scream-P100 upstream benchmark

| Workload | MTP off (tok/s) | MTP on (tok/s) | Change |
|---|---:|---:|---:|
| Fresh decode | 75.25 | 76.28 | +1.4% |
| Python edit decode | 113.73 | 107.62 | -5.4% |
| Markdown edit decode | 97.22 | 95.62 | -1.6% |
| Long read | 1655.96 | 1637.68 | -1.1% |
| Long write | 61.6732 | 58.6373 | -4.9% |
| Medium read (6K chars) | 809 | 776 | -4.1% |
| Medium read (12K chars) | 930 | 905 | -2.7% |
| Medium read (18K chars) | 1020 | 996 | -2.4% |
| Medium read (24K chars) | 1178 | 1158 | -1.7% |
| Medium read (36K chars) | 1301 | 1280 | -1.6% |
| Medium read (48K chars) | 1473 | 1471 | -0.1% |
| Medium read (72K chars) | 1662 | 1665 | +0.2% |
