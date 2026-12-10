# 2026-12-10

## Inputs: 1000, Queries 20

| solution           |   setup_time |   preproc_time |   run_time |
|:-------------------|-------------:|---------------:|-----------:|
| solution-flask     |     0.33505  |       1.00924  |   0.068595 |
| solution-pl        |     5.31812  |       0.13102  |   0.190066 |
| solution-aron-mark |     0.328347 |       0.128968 |   0.190786 |
| solution-1-flask   |     2.64017  |       1.05702  |   0.195926 |
| solution-1         |     6.2089   |       1e-06    |   0.429566 |
| solution-2         |     0.32617  |       0.419724 |   1.19108  |

## Inputs: 10000, Queries 50

| solution           |   setup_time |   preproc_time |   run_time |
|:-------------------|-------------:|---------------:|-----------:|
| solution-flask     |     0.329039 |       1.00916  |   0.160793 |
| solution-aron-mark |     0.333485 |       0.13179  |   0.288202 |
| solution-pl        |     0.33395  |       0.130834 |   0.291033 |
| solution-1-flask   |     0.335497 |       1.00941  |   0.533598 |
| solution-2         |     0.332122 |       0.407353 |  14.545    |

## Inputs: 50000, Queries 200

| solution           |   setup_time |   preproc_time |   run_time |
|:-------------------|-------------:|---------------:|-----------:|
| solution-flask     |     0.327087 |       1.00918  |   0.725676 |
| solution-pl        |     0.339332 |       0.137055 |   0.818495 |
| solution-aron-mark |     0.326189 |       0.138072 |   0.827373 |
| solution-1-flask   |     0.337341 |       1.00932  |   3.98253  |

## Inputs: 250000, Queries 500

| solution           |   setup_time |   preproc_time |   run_time |
|:-------------------|-------------:|---------------:|-----------:|
| solution-aron-mark |     0.33421  |       0.168746 |    2.71939 |
| solution-pl        |     0.328176 |       0.164403 |    2.74133 |
| solution-flask     |     0.326049 |       1.00927  |    3.29977 |

## Inputs: 1000000, Queries 1000

| solution           |   setup_time |   preproc_time |   run_time |
|:-------------------|-------------:|---------------:|-----------:|
| solution-pl        |     0.330417 |       0.244919 |    15.4102 |
| solution-aron-mark |     0.329687 |       0.241146 |    15.4428 |