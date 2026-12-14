# 2026-12-14

## Inputs: 1000, Queries 20

| solution           |   setup_time |   preproc_time |   run_time |
|:-------------------|-------------:|---------------:|-----------:|
| solution-flask     |     0.332963 |       1.00917  |   0.0709   |
| solution-pl        |     5.45127  |       0.133473 |   0.190124 |
| solution-aron-mark |     0.330589 |       0.13277  |   0.191471 |
| solution-1-flask   |     1.14728  |       1.09331  |   0.261358 |
| solution-1         |     6.66681  |       1e-06    |   0.43169  |
| solution-2         |     0.340259 |       0.428901 |   0.989074 |

## Inputs: 10000, Queries 50

| solution           |   setup_time |   preproc_time |   run_time |
|:-------------------|-------------:|---------------:|-----------:|
| solution-flask     |     0.348631 |       1.0094   |   0.166225 |
| solution-pl        |     0.336199 |       0.134332 |   0.289791 |
| solution-aron-mark |     0.342844 |       0.133083 |   0.291123 |
| solution-1-flask   |     0.364739 |       1.00953  |   0.542824 |
| solution-2         |     0.329074 |       0.420661 |   3.68738  |

## Inputs: 50000, Queries 200

| solution           |   setup_time |   preproc_time |   run_time |
|:-------------------|-------------:|---------------:|-----------:|
| solution-flask     |     0.333184 |       1.00944  |   0.723723 |
| solution-pl        |     0.334415 |       0.139529 |   0.821036 |
| solution-aron-mark |     0.33038  |       0.139274 |   0.826095 |
| solution-1-flask   |     0.339347 |       1.00948  |   3.98407  |

## Inputs: 250000, Queries 500

| solution           |   setup_time |   preproc_time |   run_time |
|:-------------------|-------------:|---------------:|-----------:|
| solution-pl        |     0.331276 |       0.16618  |    2.72528 |
| solution-aron-mark |     0.33686  |       0.265557 |    2.7592  |
| solution-flask     |     0.329988 |       1.00956  |    3.28602 |

## Inputs: 1000000, Queries 1000

| solution           |   setup_time |   preproc_time |   run_time |
|:-------------------|-------------:|---------------:|-----------:|
| solution-aron-mark |     0.330667 |       0.284064 |    15.389  |
| solution-pl        |     0.336354 |       0.238019 |    15.4329 |