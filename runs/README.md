# 2026-12-15

## Inputs: 1000, Queries 20

| solution           |   setup_time |   preproc_time |   run_time |
|:-------------------|-------------:|---------------:|-----------:|
| solution-flask     |     0.337852 |       1.00951  |   0.070107 |
| solution-1-flask   |     1.12357  |       1.0521   |   0.177185 |
| solution-pl        |     5.3277   |       0.135453 |   0.194732 |
| solution-aron-mark |     0.34005  |       0.133721 |   0.19779  |
| solution-1         |     6.49645  |       1e-06    |   0.432653 |
| solution-2         |     0.341913 |       0.444431 |   0.581763 |

## Inputs: 10000, Queries 50

| solution           |   setup_time |   preproc_time |   run_time |
|:-------------------|-------------:|---------------:|-----------:|
| solution-flask     |     0.332602 |       1.00938  |   0.168046 |
| solution-pl        |     0.345545 |       0.135834 |   0.291275 |
| solution-aron-mark |     0.346126 |       0.135601 |   0.292372 |
| solution-1-flask   |     0.350289 |       1.01145  |   0.55303  |
| solution-2         |     0.337706 |       0.427211 |   4.20832  |

## Inputs: 50000, Queries 200

| solution           |   setup_time |   preproc_time |   run_time |
|:-------------------|-------------:|---------------:|-----------:|
| solution-flask     |     0.337871 |       1.00946  |   0.747073 |
| solution-pl        |     0.333048 |       0.138841 |   0.822704 |
| solution-aron-mark |     0.343161 |       0.140455 |   0.824811 |
| solution-1-flask   |     0.359335 |       1.00947  |   4.12804  |

## Inputs: 250000, Queries 500

| solution           |   setup_time |   preproc_time |   run_time |
|:-------------------|-------------:|---------------:|-----------:|
| solution-aron-mark |     0.343768 |       0.179318 |    2.84322 |
| solution-pl        |     0.336533 |       0.17247  |    2.87365 |
| solution-flask     |     0.336318 |       1.00986  |    3.43002 |

## Inputs: 1000000, Queries 1000

| solution           |   setup_time |   preproc_time |   run_time |
|:-------------------|-------------:|---------------:|-----------:|
| solution-pl        |     0.345243 |       0.243631 |    16.745  |
| solution-aron-mark |     0.356628 |       0.247136 |    16.7912 |