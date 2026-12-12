# 2026-12-12

## Inputs: 1000, Queries 20

| solution           |   setup_time |   preproc_time |   run_time |
|:-------------------|-------------:|---------------:|-----------:|
| solution-flask     |     0.331717 |       1.00929  |   0.070386 |
| solution-1-flask   |     1.16876  |       1.10487  |   0.179325 |
| solution-pl        |     5.56857  |       0.134974 |   0.189295 |
| solution-aron-mark |     0.332408 |       0.129803 |   0.191306 |
| solution-1         |     6.35907  |       1e-06    |   0.431575 |
| solution-2         |     0.328735 |       0.431891 |   0.644383 |

## Inputs: 10000, Queries 50

| solution           |   setup_time |   preproc_time |   run_time |
|:-------------------|-------------:|---------------:|-----------:|
| solution-flask     |     0.3379   |       1.00966  |   0.170435 |
| solution-pl        |     0.335155 |       0.131285 |   0.286612 |
| solution-aron-mark |     0.335715 |       0.131689 |   0.293707 |
| solution-1-flask   |     0.340428 |       1.00931  |   0.650784 |
| solution-2         |     0.334675 |       0.404878 |   1.50613  |

## Inputs: 50000, Queries 200

| solution           |   setup_time |   preproc_time |   run_time |
|:-------------------|-------------:|---------------:|-----------:|
| solution-flask     |     0.337573 |       1.00942  |   0.785856 |
| solution-pl        |     0.364636 |       0.142334 |   0.828192 |
| solution-aron-mark |     0.346282 |       0.145222 |   0.829882 |
| solution-1-flask   |     0.341774 |       1.00971  |   4.04845  |
| solution-2         |     0.332115 |       0.457178 | 114.009    |

## Inputs: 250000, Queries 500

| solution           |   setup_time |   preproc_time |   run_time |
|:-------------------|-------------:|---------------:|-----------:|
| solution-aron-mark |     0.333178 |       0.170089 |    2.76112 |
| solution-pl        |     0.346643 |       0.169997 |    2.77807 |
| solution-flask     |     0.329472 |       1.0096   |    3.26789 |

## Inputs: 1000000, Queries 1000

| solution           |   setup_time |   preproc_time |   run_time |
|:-------------------|-------------:|---------------:|-----------:|
| solution-aron-mark |     0.333352 |       0.243187 |    15.8336 |
| solution-pl        |     0.330391 |       0.247494 |    15.9277 |