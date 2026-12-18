# 2026-12-18

## Inputs: 1000, Queries 20

| solution           |   setup_time |   preproc_time |   run_time |
|:-------------------|-------------:|---------------:|-----------:|
| solution-flask     |     1.3105   |       1.05616  |   0.097589 |
| solution-pl        |     6.12345  |       0.165809 |   0.24706  |
| solution-aron-mark |     0.420755 |       0.164438 |   0.250191 |
| solution-1-flask   |     0.424646 |       1.01025  |   0.268894 |
| solution-1         |     7.71244  |       1e-06    |   0.624468 |
| solution-2         |     0.421984 |       0.532664 |   0.998635 |

## Inputs: 10000, Queries 50

| solution           |   setup_time |   preproc_time |   run_time |
|:-------------------|-------------:|---------------:|-----------:|
| solution-flask     |     0.418921 |       1.01076  |   0.231965 |
| solution-pl        |     0.419711 |       0.164714 |   0.376851 |
| solution-aron-mark |     0.420152 |       0.166544 |   0.382122 |
| solution-1-flask   |     0.43428  |       1.01073  |   0.799361 |
| solution-2         |     0.426189 |       0.538147 |   3.21511  |

## Inputs: 50000, Queries 200

| solution           |   setup_time |   preproc_time |   run_time |
|:-------------------|-------------:|---------------:|-----------:|
| solution-flask     |     0.432361 |       1.01072  |    1.00709 |
| solution-pl        |     0.421547 |       0.176437 |    1.12139 |
| solution-aron-mark |     0.422833 |       0.177002 |    1.12591 |
| solution-1-flask   |     0.437748 |       1.01061  |    5.38658 |

## Inputs: 250000, Queries 500

| solution           |   setup_time |   preproc_time |   run_time |
|:-------------------|-------------:|---------------:|-----------:|
| solution-pl        |     0.431129 |       0.209314 |    3.56572 |
| solution-aron-mark |     0.434754 |       0.211558 |    3.66013 |
| solution-flask     |     0.428979 |       1.01102  |    4.34679 |