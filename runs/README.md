# 2026-12-23

## Inputs: 1000, Queries 20

| solution           |   setup_time |   preproc_time |   run_time |
|:-------------------|-------------:|---------------:|-----------:|
| solution-flask     |     1.35106  |       1.04071  |   0.047819 |
| solution-1-flask   |     0.293184 |       1.00929  |   0.122199 |
| solution-aron-mark |     0.298078 |       0.116193 |   0.149935 |
| solution-pl        |     4.58045  |       0.119402 |   0.153587 |
| solution-1         |     5.18899  |       1e-06    |   0.350743 |
| solution-2         |     0.299051 |       0.405324 |   0.892503 |

## Inputs: 10000, Queries 50

| solution           |   setup_time |   preproc_time |   run_time |
|:-------------------|-------------:|---------------:|-----------:|
| solution-flask     |     0.332531 |       1.00927  |   0.203081 |
| solution-aron-mark |     0.314227 |       0.145233 |   0.241252 |
| solution-pl        |     0.309639 |       0.120525 |   0.322243 |
| solution-1-flask   |     0.316563 |       1.00945  |   0.431551 |
| solution-2         |     0.299678 |       0.410947 |   1.10809  |

## Inputs: 50000, Queries 200

| solution           |   setup_time |   preproc_time |   run_time |
|:-------------------|-------------:|---------------:|-----------:|
| solution-flask     |     0.308535 |       1.00927  |   0.473357 |
| solution-aron-mark |     0.309134 |       0.115883 |   0.553444 |
| solution-pl        |     0.306372 |       0.13127  |   0.560452 |
| solution-1-flask   |     0.291926 |       1.00892  |   2.75061  |
| solution-2         |     0.300849 |       0.400462 |  24.349    |

## Inputs: 250000, Queries 500

| solution           |   setup_time |   preproc_time |   run_time |
|:-------------------|-------------:|---------------:|-----------:|
| solution-aron-mark |     0.291202 |       0.134218 |    1.94065 |
| solution-pl        |     0.301191 |       0.154614 |    2.10632 |
| solution-flask     |     0.301615 |       1.00921  |    2.48077 |
| solution-1-flask   |     0.303326 |       1.0094   |   27.1702  |

## Inputs: 1000000, Queries 1000

| solution           |   setup_time |   preproc_time |   run_time |
|:-------------------|-------------:|---------------:|-----------:|
| solution-pl        |     0.284377 |       0.220809 |    14.9538 |
| solution-aron-mark |     0.308391 |       0.24292  |    15.0969 |
| solution-flask     |     0.296891 |       1.00938  |    17.5286 |