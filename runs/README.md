# 2026-12-06

## Inputs: 1000, Queries 20

| solution           |   setup_time |   preproc_time |   run_time |
|:-------------------|-------------:|---------------:|-----------:|
| solution-flask     |     0.327856 |       1.0091   |   0.069937 |
| solution-aron-mark |     0.518548 |       0.129059 |   0.189453 |
| solution-pl        |     5.81825  |       0.130953 |   0.191604 |
| solution-1-flask   |     1.33037  |       1.05334  |   0.202576 |
| solution-1         |     6.71434  |       0        |   0.42965  |
| solution-2         |     0.330916 |       0.430802 |   0.653136 |

## Inputs: 10000, Queries 50

| solution           |   setup_time |   preproc_time |   run_time |
|:-------------------|-------------:|---------------:|-----------:|
| solution-flask     |     0.32958  |       1.00943  |   0.167269 |
| solution-aron-mark |     0.326594 |       0.131319 |   0.287093 |
| solution-pl        |     0.329258 |       0.133353 |   0.287678 |
| solution-1-flask   |     0.333168 |       1.00926  |   0.543275 |
| solution-2         |     0.329879 |       0.410489 |   1.82667  |

## Inputs: 50000, Queries 200

| solution           |   setup_time |   preproc_time |   run_time |
|:-------------------|-------------:|---------------:|-----------:|
| solution-flask     |     0.355235 |       1.00936  |   0.749025 |
| solution-pl        |     0.329143 |       0.137316 |   0.815269 |
| solution-aron-mark |     0.325443 |       0.137214 |   0.817306 |
| solution-1-flask   |     0.332751 |       1.00949  |   3.96081  |
| solution-2         |     0.333165 |       0.437342 | 203.177    |

## Inputs: 250000, Queries 500

| solution           |   setup_time |   preproc_time |   run_time |
|:-------------------|-------------:|---------------:|-----------:|
| solution-pl        |     0.348029 |       0.167936 |    2.67449 |
| solution-aron-mark |     0.3279   |       0.165379 |    2.70498 |
| solution-flask     |     0.331108 |       1.00918  |    3.28929 |

## Inputs: 1000000, Queries 1000

| solution           |   setup_time |   preproc_time |   run_time |
|:-------------------|-------------:|---------------:|-----------:|
| solution-pl        |     0.334237 |       0.26123  |    15.2024 |
| solution-aron-mark |     0.327544 |       0.241943 |    15.316  |