# 2026-12-11

## Inputs: 1000, Queries 20

| solution           |   setup_time |   preproc_time |   run_time |
|:-------------------|-------------:|---------------:|-----------:|
| solution-flask     |     0.348885 |       1.00957  |   0.071584 |
| solution-1-flask   |     1.03822  |       1.06254  |   0.180667 |
| solution-aron-mark |     0.335895 |       0.131427 |   0.197802 |
| solution-pl        |     5.30115  |       0.140455 |   0.197995 |
| solution-1         |     6.32525  |       1e-06    |   0.447762 |
| solution-2         |     0.335957 |       0.441826 |   0.591589 |

## Inputs: 10000, Queries 50

| solution           |   setup_time |   preproc_time |   run_time |
|:-------------------|-------------:|---------------:|-----------:|
| solution-flask     |     0.342611 |       1.00949  |   0.169163 |
| solution-aron-mark |     0.352479 |       0.138092 |   0.295589 |
| solution-pl        |     0.35811  |       0.138422 |   0.298683 |
| solution-1-flask   |     0.346716 |       1.00937  |   0.537054 |
| solution-2         |     0.339618 |       0.432344 |   3.27094  |

## Inputs: 50000, Queries 200

| solution           |   setup_time |   preproc_time |   run_time |
|:-------------------|-------------:|---------------:|-----------:|
| solution-flask     |     0.344416 |       1.0097   |   0.728954 |
| solution-pl        |     0.338948 |       0.145149 |   0.835913 |
| solution-aron-mark |     0.352093 |       0.140012 |   0.841388 |
| solution-1-flask   |     0.34912  |       1.01177  |   3.89965  |

## Inputs: 250000, Queries 500

| solution           |   setup_time |   preproc_time |   run_time |
|:-------------------|-------------:|---------------:|-----------:|
| solution-pl        |     0.362776 |       0.165855 |    2.78848 |
| solution-aron-mark |     0.343167 |       0.223995 |    2.84493 |
| solution-flask     |     0.344314 |       1.0096   |    3.38646 |

## Inputs: 1000000, Queries 1000

| solution           |   setup_time |   preproc_time |   run_time |
|:-------------------|-------------:|---------------:|-----------:|
| solution-aron-mark |     0.347841 |       0.251755 |    16.8442 |
| solution-pl        |     0.343255 |       0.274055 |    16.8614 |