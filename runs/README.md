# 2026-12-20

## Inputs: 1000, Queries 20

| solution           |   setup_time |   preproc_time |   run_time |
|:-------------------|-------------:|---------------:|-----------:|
| solution-flask     |     1.07678  |       1.04639  |   0.09403  |
| solution-1-flask   |     0.395587 |       1.00895  |   0.208405 |
| solution-pl        |     5.65805  |       0.146408 |   0.208445 |
| solution-aron-mark |     0.368912 |       0.144109 |   0.2128   |
| solution-1         |     6.10505  |       1e-06    |   0.503044 |
| solution-2         |     0.366968 |       0.479849 |   1.37257  |

## Inputs: 10000, Queries 50

| solution           |   setup_time |   preproc_time |   run_time |
|:-------------------|-------------:|---------------:|-----------:|
| solution-flask     |     0.370677 |       1.00874  |   0.201936 |
| solution-pl        |     0.364962 |       0.147936 |   0.309561 |
| solution-aron-mark |     0.40975  |       0.163615 |   0.32414  |
| solution-1-flask   |     0.394366 |       1.00867  |   0.711195 |
| solution-2         |     0.373287 |       0.477502 |   2.17843  |

## Inputs: 50000, Queries 200

| solution           |   setup_time |   preproc_time |   run_time |
|:-------------------|-------------:|---------------:|-----------:|
| solution-flask     |     0.364645 |       1.00885  |   0.875699 |
| solution-pl        |     0.367499 |       0.153928 |   0.935625 |
| solution-aron-mark |     0.366338 |       0.15606  |   0.943881 |
| solution-1-flask   |     0.377774 |       1.00903  |   5.30419  |
| solution-2         |     0.362836 |       0.511275 |  43.9442   |

## Inputs: 250000, Queries 500

| solution           |   setup_time |   preproc_time |   run_time |
|:-------------------|-------------:|---------------:|-----------:|
| solution-aron-mark |     0.368906 |       0.183999 |    3.61267 |
| solution-pl        |     0.364508 |       0.184518 |    3.6549  |
| solution-flask     |     0.368615 |       1.00869  |    3.98509 |