# 2026-12-22

## Inputs: 1000, Queries 20

| solution           |   setup_time |   preproc_time |   run_time |
|:-------------------|-------------:|---------------:|-----------:|
| solution-flask     |     1.05448  |       1.10749  |   0.097487 |
| solution-1-flask   |     0.514229 |       1.01231  |   0.264083 |
| solution-aron-mark |     0.415782 |       0.160676 |   0.281336 |
| solution-pl        |     5.68633  |       0.172072 |   0.282667 |
| solution-1         |     7.23519  |       1e-06    |   0.591136 |
| solution-2         |     0.420584 |       0.522785 |   1.71549  |

## Inputs: 10000, Queries 50

| solution           |   setup_time |   preproc_time |   run_time |
|:-------------------|-------------:|---------------:|-----------:|
| solution-flask     |     0.414706 |       1.01075  |   0.226362 |
| solution-aron-mark |     0.417959 |       0.166524 |   0.377228 |
| solution-pl        |     0.41341  |       0.166137 |   0.37846  |
| solution-1-flask   |     0.422306 |       1.01047  |   0.784931 |
| solution-2         |     0.411197 |       0.501394 |  12.7625   |

## Inputs: 50000, Queries 200

| solution           |   setup_time |   preproc_time |   run_time |
|:-------------------|-------------:|---------------:|-----------:|
| solution-flask     |     0.427577 |       1.01052  |    0.99876 |
| solution-aron-mark |     0.417041 |       0.17271  |    1.12403 |
| solution-pl        |     0.413392 |       0.176781 |    1.13258 |
| solution-1-flask   |     0.426231 |       1.01054  |    5.45137 |

## Inputs: 250000, Queries 500

| solution           |   setup_time |   preproc_time |   run_time |
|:-------------------|-------------:|---------------:|-----------:|
| solution-aron-mark |     0.421109 |       0.207001 |    3.48565 |
| solution-pl        |     0.413594 |       0.208364 |    3.48937 |
| solution-flask     |     0.413941 |       1.01089  |    4.30565 |