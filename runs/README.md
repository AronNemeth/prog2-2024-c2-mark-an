# 2026-12-29

## Inputs: 1000, Queries 20

| solution           |   setup_time |   preproc_time |   run_time |
|:-------------------|-------------:|---------------:|-----------:|
| solution-flask     |     1.47791  |       1.05462  |   0.105908 |
| solution-pl        |     6.51328  |       0.173278 |   0.255442 |
| solution-aron-mark |     0.447107 |       0.16812  |   0.256954 |
| solution-1-flask   |     0.436701 |       1.01041  |   0.264089 |
| solution-1         |     8.15592  |       1e-06    |   0.593886 |
| solution-2         |     0.433141 |       0.558371 |   1.29199  |

## Inputs: 10000, Queries 50

| solution           |   setup_time |   preproc_time |   run_time |
|:-------------------|-------------:|---------------:|-----------:|
| solution-flask     |     0.442668 |       1.01114  |   0.233453 |
| solution-aron-mark |     0.443659 |       0.171355 |   0.389795 |
| solution-pl        |     0.452791 |       0.176153 |   0.389927 |
| solution-1-flask   |     0.436831 |       1.01109  |   0.788725 |
| solution-2         |     0.430129 |       0.523782 |  12.6467   |

## Inputs: 50000, Queries 200

| solution           |   setup_time |   preproc_time |   run_time |
|:-------------------|-------------:|---------------:|-----------:|
| solution-aron-mark |     0.484831 |       0.179514 |    1.13319 |
| solution-pl        |     0.434481 |       0.177132 |    1.13654 |
| solution-flask     |     0.424897 |       1.01093  |    1.15118 |
| solution-1-flask   |     0.433656 |       1.01087  |    5.39992 |

## Inputs: 250000, Queries 500

| solution           |   setup_time |   preproc_time |   run_time |
|:-------------------|-------------:|---------------:|-----------:|
| solution-pl        |     0.427305 |       0.210109 |    3.65322 |
| solution-aron-mark |     0.451882 |       0.216088 |    3.69593 |
| solution-flask     |     0.441475 |       1.01097  |    4.4825  |