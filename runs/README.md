# 2026-12-26

## Inputs: 1000, Queries 20

| solution           |   setup_time |   preproc_time |   run_time |
|:-------------------|-------------:|---------------:|-----------:|
| solution-flask     |     1.47982  |       1.07358  |   0.047567 |
| solution-aron-mark |     0.787972 |       0.11488  |   0.153062 |
| solution-pl        |     2.37847  |       0.11593  |   0.161066 |
| solution-1-flask   |     0.479385 |       1.00799  |   0.16291  |
| solution-1         |     5.38638  |       1e-06    |   0.403254 |
| solution-2         |     3.52167  |       0.390423 |   0.883974 |

## Inputs: 10000, Queries 50

| solution           |   setup_time |   preproc_time |   run_time |
|:-------------------|-------------:|---------------:|-----------:|
| solution-flask     |     0.309974 |       1.00812  |   0.123269 |
| solution-pl        |     0.309137 |       0.12967  |   0.233564 |
| solution-aron-mark |     0.302192 |       0.150094 |   0.237497 |
| solution-1-flask   |     0.302639 |       1.00799  |   0.517642 |
| solution-2         |     0.301553 |       0.366106 |   3.17615  |

## Inputs: 50000, Queries 200

| solution           |   setup_time |   preproc_time |   run_time |
|:-------------------|-------------:|---------------:|-----------:|
| solution-flask     |     0.294699 |       1.00761  |   0.651003 |
| solution-aron-mark |     0.293394 |       0.125067 |   0.705654 |
| solution-pl        |     0.296274 |       0.124595 |   0.708582 |
| solution-1-flask   |     0.301561 |       1.00785  |   3.97254  |

## Inputs: 250000, Queries 500

| solution           |   setup_time |   preproc_time |   run_time |
|:-------------------|-------------:|---------------:|-----------:|
| solution-pl        |     0.298292 |       0.149107 |    3.0205  |
| solution-aron-mark |     0.292618 |       0.14857  |    3.0265  |
| solution-flask     |     0.295496 |       1.00799  |    3.25387 |