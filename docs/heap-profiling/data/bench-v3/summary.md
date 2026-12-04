## Instructions per alloc+free pair (instr, rate 512 KiB)

| design | 32 B | 4096 B |
|---|---|---|
| compiled-off | 77.3 ± 0.0 | 1010.7 ± 0.8 |
| compiled-off-fp | 79.3 ± 0.0 | 1019.8 ± 1.4 |
| countdown-main | 140.4 ± 0.0 | 1224.9 ± 1.3 |
| refill-main | 111.6 ± 0.0 | 1228.2 ± 1.1 |
| countdown-secondary | 158.4 ± 0.0 | 1107.9 ± 1.7 |
| refill-secondary | 82.7 ± 0.0 | 1075.7 ± 0.9 |

## Split instructions per op (rate 512 KiB)

| design | alloc 32 B | free 32 B | alloc 4096 B | free 4096 B |
|---|---|---|---|---|
| compiled-off | 52.9 ± 0.0 | 43.5 ± 0.0 | 1352.3 ± 1.2 | 611.4 ± 0.8 |
| compiled-off-fp | 54.0 ± 0.0 | 44.5 ± 0.0 | 1357.2 ± 1.3 | 616.2 ± 0.9 |
| countdown-main | 87.0 ± 0.0 | 71.6 ± 0.0 | 1529.7 ± 2.1 | 652.7 ± 0.5 |
| refill-main | 56.1 ± 0.1 | 74.6 ± 0.0 | 1531.9 ± 1.2 | 653.4 ± 1.9 |
| countdown-secondary | 133.0 ± 0.0 | 44.5 ± 0.0 | 1506.5 ± 2.3 | 666.9 ± 1.6 |
| refill-secondary | 55.2 ± 0.0 | 47.5 ± 0.0 | 1474.4 ± 1.4 | 660.9 ± 8.7 |

## Rate sweep: split instructions per op, 32 B (alloc / free / samples per 1k ops)

| design | 0 | 4096 | 65536 | 524288 | 4194304 |
|---|---|---|---|---|---|
| countdown-main | 86.0 ± 0.0 / 71.5 ± 0.0 / 0.000 ± 0.000 | 116.4 ± 0.3 / 76.5 ± 0.0 / 7.760 ± 0.019 | 93.4 ± 0.1 / 72.2 ± 0.0 / 0.491 ± 0.003 | 87.0 ± 0.0 / 71.6 ± 0.0 / 0.062 ± 0.001 | 86.1 ± 0.0 / 71.6 ± 0.0 / 0.008 ± 0.001 |
| refill-main | 54.9 ± 0.0 / 74.5 ± 0.0 / 0.000 ± 0.000 | 90.6 ± 0.2 / 79.4 ± 0.0 / 7.785 ± 0.019 | 63.0 ± 0.1 / 75.2 ± 0.0 / 0.491 ± 0.003 | 56.1 ± 0.1 / 74.6 ± 0.0 / 0.061 ± 0.003 | 55.1 ± 0.0 / 74.6 ± 0.0 / 0.007 ± 0.001 |
| countdown-secondary | 133.0 ± 0.0 / 44.5 ± 0.0 / 0.000 ± 0.000 | 182.9 ± 0.6 / 77.0 ± 0.3 / 7.775 ± 0.026 | 133.5 ± 0.0 / 44.7 ± 0.0 / 0.491 ± 0.005 | 133.0 ± 0.0 / 44.5 ± 0.0 / 0.060 ± 0.002 | 133.0 ± 0.0 / 44.5 ± 0.0 / 0.008 ± 0.001 |
| refill-secondary | 55.0 ± 0.0 / 47.5 ± 0.0 / 0.000 ± 0.000 | 110.9 ± 0.6 / 80.3 ± 0.4 / 7.787 ± 0.028 | 56.2 ± 0.0 / 47.7 ± 0.0 / 0.486 ± 0.005 | 55.2 ± 0.0 / 47.5 ± 0.0 / 0.060 ± 0.001 | 55.0 ± 0.0 / 47.5 ± 0.0 / 0.007 ± 0.001 |

## Batch latency, 64 alloc+free, ns (mean ± 95% CI across rounds of per-run percentiles)


### 32 B

| design | p50 | p99 | p99.9 | p99.99 |
|---|---|---|---|---|
| compiled-off | 250 ± 0 | 346 ± 74 | 471 ± 129 | 12604 ± 10416 |
| compiled-off-fp | 250 ± 0 | 325 ± 56 | 467 ± 134 | 11225 ± 10019 |
| countdown-main | 333 ± 0 | 450 ± 12 | 625 ± 99 | 8238 ± 832 |
| refill-main | 279 ± 14 | 375 ± 0 | 608 ± 66 | 7562 ± 1224 |
| countdown-secondary | 483 ± 151 | 671 ± 207 | 1188 ± 647 | 22596 ± 21111 |
| refill-secondary | 250 ± 0 | 333 ± 0 | 579 ± 70 | 6963 ± 2497 |

### 4096 B

| design | p50 | p99 | p99.9 | p99.99 |
|---|---|---|---|---|
| compiled-off | 3483 ± 51 | 6542 ± 1230 | 37500 ± 20592 | 192879 ± 167248 |
| compiled-off-fp | 3458 ± 47 | 5504 ± 943 | 17434 ± 7696 | 79925 ± 52113 |
| countdown-main | 3667 ± 64 | 11642 ± 2615 | 33887 ± 26743 | 152854 ± 73894 |
| refill-main | 3642 ± 57 | 11229 ± 1195 | 36346 ± 21616 | 181821 ± 76754 |
| countdown-secondary | 3642 ± 177 | 5846 ± 1011 | 20329 ± 12523 | 64800 ± 53028 |
| refill-secondary | 3542 ± 47 | 5400 ± 848 | 16058 ± 9403 | 45400 ± 35949 |

## Peak footprint, KiB (200k live 64 B objects)

| design | rate 512 KiB | rate 4 KiB |
|---|---|---|
| compiled-off | 15357 ± 7 | - |
| compiled-off-fp | 15371 ± 6 | - |
| countdown-main | 15794 ± 40 | 28870 ± 52 |
| refill-main | 15797 ± 54 | 29027 ± 367 |
| countdown-secondary | 15826 ± 42 | 65875 ± 483 |
| refill-secondary | 15822 ± 58 | 64646 ± 738 |

## Criterion mean ns per element (one variant per process)

| design | variant | immediate_free | medium_allocs | mixed | small_allocs |
|---|---|---|---|---|---|
| compiled-off | disabled | 3.15 ± 0.06 | 56.41 ± 2.18 | 9.60 ± 0.08 | 3.61 ± 0.13 |
| compiled-off-fp | disabled | 3.14 ± 0.05 | 58.55 ± 3.72 | 9.59 ± 0.33 | 3.64 ± 0.16 |
| countdown-main | disabled | 4.60 ± 0.14 | 57.09 ± 0.47 | 10.61 ± 0.12 | 5.10 ± 0.15 |
| countdown-main | inactive | 5.02 ± 0.05 | 58.16 ± 2.97 | 10.80 ± 0.15 | 5.37 ± 0.17 |
| countdown-main | active | 5.27 ± 0.21 | 75.24 ± 5.20 | 12.21 ± 0.65 | 5.44 ± 0.17 |
| refill-main | disabled | 3.90 ± 0.27 | 61.93 ± 8.16 | 11.47 ± 0.68 | 4.33 ± 0.12 |
| refill-main | inactive | 4.01 ± 0.08 | 59.46 ± 3.88 | 11.69 ± 0.25 | 4.46 ± 0.09 |
| refill-main | active | 4.19 ± 0.19 | 73.39 ± 3.91 | 13.00 ± 0.09 | 4.46 ± 0.12 |
| countdown-secondary | disabled | 5.90 ± 0.02 | 58.71 ± 1.95 | 11.71 ± 0.35 | 6.46 ± 0.14 |
| countdown-secondary | inactive | 5.96 ± 0.12 | 57.94 ± 2.40 | 11.51 ± 0.40 | 6.35 ± 0.03 |
| countdown-secondary | active | 5.91 ± 0.02 | 58.03 ± 0.50 | 13.02 ± 0.04 | 6.40 ± 0.09 |
| refill-secondary | disabled | 3.14 ± 0.01 | 57.85 ± 1.36 | 10.60 ± 0.15 | 3.62 ± 0.01 |
| refill-secondary | inactive | 3.14 ± 0.01 | 57.32 ± 2.20 | 10.49 ± 0.46 | 3.64 ± 0.02 |
| refill-secondary | active | 3.24 ± 0.14 | 58.94 ± 1.94 | 12.85 ± 0.34 | 3.74 ± 0.12 |
