# 2026-12-01

## Inputs: 1000, Queries 20

| solution           |   setup_time |   preproc_time |   run_time |
|:-------------------|-------------:|---------------:|-----------:|
| solution-flask     |     0.797774 |       1.00801  |   0.049998 |
| solution-aron-mark |     0.796105 |       0.116549 |   0.162379 |
| solution-pl        |     2.01528  |       0.117808 |   0.16276  |
| solution-1-flask   |     1.21813  |       1.08892  |   0.164045 |
| solution-1         |     5.12911  |       1e-06    |   0.399859 |
| solution-2         |     3.31826  |       0.385706 |   0.668918 |

## Inputs: 10000, Queries 50

| solution           |   setup_time |   preproc_time |   run_time |
|:-------------------|-------------:|---------------:|-----------:|
| solution-flask     |     0.303141 |       1.00829  |   0.126451 |
| solution-aron-mark |     0.305269 |       0.120335 |   0.234816 |
| solution-pl        |     0.307586 |       0.120498 |   0.240046 |
| solution-1-flask   |     0.309415 |       1.00804  |   0.521904 |
| solution-2         |     0.460317 |       0.379606 |   1.55764  |

## Inputs: 50000, Queries 200

| solution           |   setup_time |   preproc_time |   run_time |
|:-------------------|-------------:|---------------:|-----------:|
| solution-flask     |     0.298699 |       1.00875  |   0.647112 |
| solution-pl        |     0.303306 |       0.12489  |   0.693379 |
| solution-aron-mark |     0.296936 |       0.125331 |   0.711628 |
| solution-1-flask   |     0.30274  |       1.00833  |   4.00157  |
| solution-2         |     0.307201 |       0.420544 | 312.296    |

## Inputs: 250000, Queries 500

| solution           |   setup_time |   preproc_time |   run_time |
|:-------------------|-------------:|---------------:|-----------:|
| solution-pl        |     0.300066 |       0.148182 |    3.13145 |
| solution-aron-mark |     0.310631 |       0.153874 |    3.1444  |
| solution-flask     |     0.30231  |       1.00819  |    3.4135  |