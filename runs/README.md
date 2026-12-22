# 2026-12-22

## Inputs: 1000, Queries 20

| solution           |   setup_time |   preproc_time |   run_time |
|:-------------------|-------------:|---------------:|-----------:|
| solution-flask     |     1.3118   |       1.05248  |   0.099566 |
| solution-aron-mark |     0.42584  |       0.166272 |   0.248184 |
| solution-pl        |     6.63788  |       0.170156 |   0.250442 |
| solution-1-flask   |     0.439736 |       1.01007  |   0.261943 |
| solution-1         |     7.52678  |       1e-06    |   0.592349 |
| solution-2         |     0.42365  |       0.531773 |   1.46809  |

## Inputs: 10000, Queries 50

| solution           |   setup_time |   preproc_time |   run_time |
|:-------------------|-------------:|---------------:|-----------:|
| solution-flask     |     0.447765 |       1.01237  |   0.229251 |
| solution-aron-mark |     0.427326 |       0.167571 |   0.389269 |
| solution-pl        |     0.447286 |       0.206471 |   0.454548 |
| solution-1-flask   |     0.434685 |       1.01083  |   0.798561 |
| solution-2         |     0.427549 |       0.517379 |   3.8614   |

## Inputs: 50000, Queries 200

| solution           |   setup_time |   preproc_time |   run_time |
|:-------------------|-------------:|---------------:|-----------:|
| solution-flask     |     0.43312  |       1.01081  |   0.997137 |
| solution-pl        |     0.439254 |       0.17836  |   1.11858  |
| solution-aron-mark |     0.432014 |       0.180661 |   1.12141  |
| solution-1-flask   |     0.429489 |       1.01072  |   5.45013  |

## Inputs: 250000, Queries 500

| solution           |   setup_time |   preproc_time |   run_time |
|:-------------------|-------------:|---------------:|-----------:|
| solution-aron-mark |     0.462099 |       0.213397 |    3.54177 |
| solution-pl        |     0.429122 |       0.211256 |    3.56401 |
| solution-flask     |     0.426112 |       1.01146  |    4.59433 |