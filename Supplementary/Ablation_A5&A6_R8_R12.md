# Additional Ablation Studies

## Effectiveness of VAC and ACAM at Different Iteration Depths

To further evaluate the effectiveness of VAC and ACAM
in deeper iterative separation, we extend the ablation
study in Table 2 to R = 8 and R = 12 on LRS2.

All other model components remain unchanged between
A5 (w/o VAC & ACAM) and A6 (full VAM-Net).

| R | Setting | Params (M) | SI-SNRi (dB) | PESQ |
|---|---|---:|---:|---:|
| 4 | A5 | 0.79 | 15.0 | 3.11 |
| 4 | A6 | 0.98 | 15.2 | 3.16 |
| 8 | A5 | 0.79 | 15.8 | 3.20 |
| 8 | A6 | 0.98 | 16.3 | 3.27 |
| 12 | A5 | 0.79 | 16.0 | 3.21 |
| 12 | A6 | 0.98 | 16.6 | 3.31 |

## Performance Gains

| R | SI-SNRi Gain (dB) | Additional Params (M) |
|---|---:|---:|
| 4 | +0.2 | 0.19 |
| 8 | +0.5 | 0.19 |
| 12 | +0.6 | 0.19 |

The results support the effectiveness of repeated
visual guidance in deeper iterative separation,
with unchanged parameter overhead.
