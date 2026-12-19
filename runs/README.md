# 2026-12-19

## Inputs: 1000, Queries 20

| solution           |   setup_time |   preproc_time |   run_time |
|:-------------------|-------------:|---------------:|-----------:|
| solution-flask     |     0.829271 |       1.03405  |   0.068589 |
| solution-1-flask   |     0.288375 |       1.00728  |   0.158295 |
| solution-aron-mark |     0.294305 |       0.115161 |   0.165954 |
| solution-pl        |     4.57405  |       0.117082 |   0.188512 |
| solution-1         |     5.0103   |       1e-06    |   0.400953 |
| solution-2         |     0.284464 |       0.3633   |   0.552893 |

## Inputs: 10000, Queries 50

| solution           |   setup_time |   preproc_time |   run_time |
|:-------------------|-------------:|---------------:|-----------:|
| solution-flask     |     0.290172 |       1.00729  |   0.161693 |
| solution-aron-mark |     0.291562 |       0.15004  |   0.269379 |
| solution-pl        |     0.289807 |       0.121486 |   0.374642 |
| solution-1-flask   |     0.300328 |       1.00765  |   0.511938 |
| solution-2         |     0.293924 |       0.367079 |   1.68549  |

## Inputs: 50000, Queries 200

| solution           |   setup_time |   preproc_time |   run_time |
|:-------------------|-------------:|---------------:|-----------:|
| solution-aron-mark |     0.319284 |       0.125028 |   0.83376  |
| solution-flask     |     0.322165 |       1.00872  |   0.839784 |
| solution-pl        |     0.326098 |       0.136595 |   0.903512 |
| solution-1-flask   |     0.293259 |       1.00804  |   3.86612  |
| solution-2         |     0.288242 |       0.388681 | 212.449    |

## Inputs: 250000, Queries 500

| solution           |   setup_time |   preproc_time |   run_time |
|:-------------------|-------------:|---------------:|-----------:|
| solution-aron-mark |     0.297077 |       0.14906  |    3.35788 |
| solution-pl        |     0.292727 |       0.151711 |    3.4202  |
| solution-flask     |     0.323895 |       1.0086   |    3.66262 |