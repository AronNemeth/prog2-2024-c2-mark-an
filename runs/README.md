# 2026-12-03

## Inputs: 1000, Queries 20

| solution           |   setup_time |   preproc_time |   run_time |
|:-------------------|-------------:|---------------:|-----------:|
| solution-flask     |     0.312369 |       1.00966  |   0.045394 |
| solution-1-flask   |     0.916413 |       1.04913  |   0.126822 |
| solution-aron-mark |     0.269144 |       0.105248 |   0.146185 |
| solution-pl        |     4.50109  |       0.120483 |   0.14948  |
| solution-1         |     5.35614  |       0        |   0.359372 |
| solution-2         |     0.273125 |       0.373345 |   0.740645 |

## Inputs: 10000, Queries 50

| solution           |   setup_time |   preproc_time |   run_time |
|:-------------------|-------------:|---------------:|-----------:|
| solution-flask     |     0.34553  |       1.00998  |   0.108682 |
| solution-pl        |     0.298211 |       0.12048  |   0.213543 |
| solution-aron-mark |     0.320684 |       0.133447 |   0.214394 |
| solution-1-flask   |     0.321213 |       1.00985  |   0.402828 |
| solution-2         |     0.311265 |       0.395597 |   2.01933  |

## Inputs: 50000, Queries 200

| solution           |   setup_time |   preproc_time |   run_time |
|:-------------------|-------------:|---------------:|-----------:|
| solution-flask     |     0.315799 |       1.00947  |   0.45866  |
| solution-aron-mark |     0.381339 |       0.129709 |   0.572767 |
| solution-pl        |     0.351725 |       0.150917 |   0.588451 |
| solution-1-flask   |     0.331797 |       1.00981  |   3.08368  |
| solution-2         |     0.360549 |       0.425124 |  85.0186   |

## Inputs: 250000, Queries 500

| solution           |   setup_time |   preproc_time |   run_time |
|:-------------------|-------------:|---------------:|-----------:|
| solution-pl        |     0.325369 |       0.144017 |    2.00036 |
| solution-aron-mark |     0.313024 |       0.145129 |    2.0506  |
| solution-flask     |     0.280429 |       1.00949  |    2.45549 |

## Inputs: 1000000, Queries 1000

| solution           |   setup_time |   preproc_time |   run_time |
|:-------------------|-------------:|---------------:|-----------:|
| solution-pl        |     0.326876 |       0.207874 |    14.6071 |
| solution-aron-mark |     0.340906 |       0.197632 |    15.6102 |
| solution-flask     |     0.322805 |       1.00931  |    17.9871 |