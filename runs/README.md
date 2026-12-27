# 2026-12-27

## Inputs: 1000, Queries 20

| solution           |   setup_time |   preproc_time |   run_time |
|:-------------------|-------------:|---------------:|-----------:|
| solution-flask     |     1.34651  |       1.07586  |   0.072951 |
| solution-1-flask   |     0.354743 |       1.00976  |   0.181575 |
| solution-pl        |     5.76587  |       0.146682 |   0.203957 |
| solution-aron-mark |     0.34425  |       0.134294 |   0.204723 |
| solution-1         |     6.54567  |       1e-06    |   0.44876  |
| solution-2         |     0.363035 |       0.464003 |   0.962789 |

## Inputs: 10000, Queries 50

| solution           |   setup_time |   preproc_time |   run_time |
|:-------------------|-------------:|---------------:|-----------:|
| solution-flask     |     0.36802  |       1.00987  |   0.18376  |
| solution-pl        |     0.35373  |       0.135722 |   0.308608 |
| solution-aron-mark |     0.364199 |       0.15018  |   0.385111 |
| solution-1-flask   |     0.375425 |       1.01048  |   0.651742 |
| solution-2         |     0.344475 |       0.486629 |   1.81288  |

## Inputs: 50000, Queries 200

| solution           |   setup_time |   preproc_time |   run_time |
|:-------------------|-------------:|---------------:|-----------:|
| solution-flask     |     0.332304 |       1.00971  |   0.741366 |
| solution-pl        |     0.335153 |       0.144445 |   0.831361 |
| solution-aron-mark |     0.350769 |       0.150432 |   0.897536 |
| solution-1-flask   |     0.368013 |       1.01002  |   4.19407  |
| solution-2         |     0.34088  |       0.461827 |  22.3752   |

## Inputs: 250000, Queries 500

| solution           |   setup_time |   preproc_time |   run_time |
|:-------------------|-------------:|---------------:|-----------:|
| solution-pl        |     0.337229 |       0.167684 |    2.7196  |
| solution-aron-mark |     0.335946 |       0.168174 |    2.72707 |
| solution-flask     |     0.331739 |       1.00966  |    3.29043 |

## Inputs: 1000000, Queries 1000

| solution           |   setup_time |   preproc_time |   run_time |
|:-------------------|-------------:|---------------:|-----------:|
| solution-pl        |     0.344283 |       0.249428 |    17.1195 |
| solution-aron-mark |     0.341283 |       0.247549 |    17.1946 |