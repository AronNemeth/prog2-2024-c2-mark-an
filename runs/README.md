# 2026-11-30

## Inputs: 1000, Queries 20

| solution           |   setup_time |   preproc_time |   run_time |
|:-------------------|-------------:|---------------:|-----------:|
| solution-flask     |     0.30149  |       1.00788  |   0.049137 |
| solution-aron-mark |     0.293465 |       0.11394  |   0.155568 |
| solution-pl        |     2.52342  |       0.116829 |   0.15772  |
| solution-1-flask   |     1.34009  |       1.07064  |   0.164978 |
| solution-1         |     5.3673   |       1e-06    |   0.399232 |
| solution-2         |     3.7295   |       0.388612 |   0.570817 |

## Inputs: 10000, Queries 50

| solution           |   setup_time |   preproc_time |   run_time |
|:-------------------|-------------:|---------------:|-----------:|
| solution-flask     |     0.297301 |       1.00759  |   0.120388 |
| solution-aron-mark |     0.296428 |       0.118731 |   0.222874 |
| solution-pl        |     0.292992 |       0.123851 |   0.260824 |
| solution-1-flask   |     0.300215 |       1.00783  |   0.518389 |
| solution-2         |     0.297577 |       0.370697 |   2.66816  |

## Inputs: 50000, Queries 200

| solution           |   setup_time |   preproc_time |   run_time |
|:-------------------|-------------:|---------------:|-----------:|
| solution-flask     |     0.297889 |       1.00794  |   0.66346  |
| solution-aron-mark |     0.295446 |       0.125293 |   0.705558 |
| solution-pl        |     0.294536 |       0.121602 |   0.725881 |
| solution-1-flask   |     0.290604 |       1.00804  |   3.99701  |
| solution-2         |     0.298066 |       0.397885 |  24.5167   |

## Inputs: 250000, Queries 500

| solution           |   setup_time |   preproc_time |   run_time |
|:-------------------|-------------:|---------------:|-----------:|
| solution-pl        |     0.293492 |       0.147218 |    3.1284  |
| solution-aron-mark |     0.292676 |       0.150238 |    3.12871 |
| solution-flask     |     0.291845 |       1.00764  |    3.35819 |