# 2026-12-24

## Inputs: 1000, Queries 20

| solution           |   setup_time |   preproc_time |   run_time |
|:-------------------|-------------:|---------------:|-----------:|
| solution-flask     |     1.06686  |       1.03876  |   0.103414 |
| solution-pl        |     5.89231  |       0.169743 |   0.251384 |
| solution-aron-mark |     0.44014  |       0.171282 |   0.255422 |
| solution-1-flask   |     0.431237 |       1.01045  |   0.275643 |
| solution-1         |     7.53608  |       1e-06    |   0.596028 |
| solution-2         |     0.43499  |       0.543729 |   0.857923 |

## Inputs: 10000, Queries 50

| solution           |   setup_time |   preproc_time |   run_time |
|:-------------------|-------------:|---------------:|-----------:|
| solution-flask     |     0.445514 |       1.01091  |   0.25911  |
| solution-pl        |     0.42746  |       0.168096 |   0.397893 |
| solution-aron-mark |     0.474154 |       0.277902 |   0.468657 |
| solution-1-flask   |     0.44247  |       1.01068  |   0.793255 |
| solution-2         |     0.444994 |       0.523555 |   4.27659  |

## Inputs: 50000, Queries 200

| solution           |   setup_time |   preproc_time |   run_time |
|:-------------------|-------------:|---------------:|-----------:|
| solution-flask     |     0.425911 |       1.01083  |    1.01012 |
| solution-pl        |     0.435457 |       0.177096 |    1.13677 |
| solution-aron-mark |     0.432145 |       0.181148 |    1.15961 |
| solution-1-flask   |     0.432312 |       1.01059  |    5.38799 |

## Inputs: 250000, Queries 500

| solution           |   setup_time |   preproc_time |   run_time |
|:-------------------|-------------:|---------------:|-----------:|
| solution-pl        |     0.434878 |       0.207397 |    3.58396 |
| solution-aron-mark |     0.447832 |       0.207718 |    3.62731 |
| solution-flask     |     0.424044 |       1.01053  |    4.66298 |