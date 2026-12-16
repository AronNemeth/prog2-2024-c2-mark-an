# 2026-12-16

## Inputs: 1000, Queries 20

| solution           |   setup_time |   preproc_time |   run_time |
|:-------------------|-------------:|---------------:|-----------:|
| solution-flask     |     0.323306 |       1.00913  |   0.071012 |
| solution-1-flask   |     1.10259  |       1.06166  |   0.177867 |
| solution-pl        |     5.3304   |       0.160558 |   0.197525 |
| solution-aron-mark |     0.329538 |       0.128942 |   0.242283 |
| solution-1         |     6.88084  |       1e-06    |   0.428948 |
| solution-2         |     0.325751 |       0.558733 |   0.638977 |

## Inputs: 10000, Queries 50

| solution           |   setup_time |   preproc_time |   run_time |
|:-------------------|-------------:|---------------:|-----------:|
| solution-flask     |     0.326912 |       1.00923  |   0.166629 |
| solution-aron-mark |     0.32795  |       0.130527 |   0.288077 |
| solution-pl        |     0.324054 |       0.13211  |   0.304822 |
| solution-1-flask   |     0.328224 |       1.00925  |   0.545769 |
| solution-2         |     0.326861 |       0.394243 |   1.50727  |

## Inputs: 50000, Queries 200

| solution           |   setup_time |   preproc_time |   run_time |
|:-------------------|-------------:|---------------:|-----------:|
| solution-flask     |     0.328078 |       1.00944  |   0.713717 |
| solution-aron-mark |     0.32563  |       0.139344 |   0.808728 |
| solution-pl        |     0.328199 |       0.137826 |   0.813803 |
| solution-1-flask   |     0.336383 |       1.00956  |   4.01181  |
| solution-2         |     0.326268 |       0.444394 | 316.983    |

## Inputs: 250000, Queries 500

| solution           |   setup_time |   preproc_time |   run_time |
|:-------------------|-------------:|---------------:|-----------:|
| solution-aron-mark |     0.339006 |       0.166821 |    2.70471 |
| solution-pl        |     0.329151 |       0.176383 |    2.72388 |
| solution-flask     |     0.327168 |       1.00938  |    3.32026 |

## Inputs: 1000000, Queries 1000

| solution           |   setup_time |   preproc_time |   run_time |
|:-------------------|-------------:|---------------:|-----------:|
| solution-aron-mark |     0.34833  |       0.268384 |    16.0864 |
| solution-pl        |     0.334177 |       0.303619 |    16.2458 |