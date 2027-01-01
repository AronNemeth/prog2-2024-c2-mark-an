# 2027-01-01

## Inputs: 1000, Queries 20

| solution           |   setup_time |   preproc_time |   run_time |
|:-------------------|-------------:|---------------:|-----------:|
| solution-flask     |     1.39796  |       1.09318  |   0.09443  |
| solution-aron-mark |     6.06961  |       0.169305 |   0.253188 |
| solution-pl        |     0.437584 |       0.174363 |   0.255048 |
| solution-1-flask   |     0.44624  |       1.01048  |   0.267477 |
| solution-1         |     7.68724  |       1e-06    |   0.606711 |
| solution-2         |     0.438496 |       0.556632 |   0.803672 |

## Inputs: 10000, Queries 50

| solution           |   setup_time |   preproc_time |   run_time |
|:-------------------|-------------:|---------------:|-----------:|
| solution-flask     |     0.434022 |       1.01058  |   0.231237 |
| solution-pl        |     0.430933 |       0.171643 |   0.384758 |
| solution-aron-mark |     0.434774 |       0.168671 |   0.392456 |
| solution-1-flask   |     0.434486 |       1.01062  |   0.811569 |
| solution-2         |     0.433465 |       0.527255 |   2.45145  |

## Inputs: 50000, Queries 200

| solution           |   setup_time |   preproc_time |   run_time |
|:-------------------|-------------:|---------------:|-----------:|
| solution-flask     |     0.425163 |       1.01066  |    1.01196 |
| solution-pl        |     0.438755 |       0.182173 |    1.13847 |
| solution-aron-mark |     0.428478 |       0.178283 |    1.14396 |
| solution-1-flask   |     0.43622  |       1.01082  |    5.48573 |
| solution-2         |     0.427372 |       0.558908 |  165.974   |

## Inputs: 250000, Queries 500

| solution           |   setup_time |   preproc_time |   run_time |
|:-------------------|-------------:|---------------:|-----------:|
| solution-aron-mark |     0.430196 |       0.210593 |    3.60524 |
| solution-pl        |     0.432306 |       0.212425 |    3.61034 |
| solution-flask     |     0.426186 |       1.01025  |    4.37057 |