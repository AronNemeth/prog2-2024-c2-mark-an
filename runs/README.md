# 2026-11-29

## Inputs: 1000, Queries 20

| solution           |   setup_time |   preproc_time |   run_time |
|:-------------------|-------------:|---------------:|-----------:|
| solution-flask     |     0.261862 |       1.00893  |   0.046223 |
| solution-1-flask   |     0.985861 |       1.05826  |   0.133538 |
| solution-pl        |     4.38086  |       0.102531 |   0.138857 |
| solution-aron-mark |     0.266767 |       0.101189 |   0.140671 |
| solution-1         |     4.86226  |       0        |   0.332853 |
| solution-2         |     0.2601   |       0.354587 |   0.77166  |

## Inputs: 10000, Queries 50

| solution           |   setup_time |   preproc_time |   run_time |
|:-------------------|-------------:|---------------:|-----------:|
| solution-flask     |     0.261783 |       1.00931  |   0.10435  |
| solution-aron-mark |     0.264346 |       0.105513 |   0.198645 |
| solution-pl        |     0.266077 |       0.103775 |   0.198917 |
| solution-1-flask   |     0.264437 |       1.0092   |   0.374802 |
| solution-2         |     0.258776 |       0.334729 |   2.12169  |

## Inputs: 50000, Queries 200

| solution           |   setup_time |   preproc_time |   run_time |
|:-------------------|-------------:|---------------:|-----------:|
| solution-flask     |     0.270046 |       1.00927  |   0.460235 |
| solution-aron-mark |     0.288093 |       0.117809 |   0.536529 |
| solution-pl        |     0.274034 |       0.112633 |   0.548036 |
| solution-1-flask   |     0.275951 |       1.00874  |   2.9434   |
| solution-2         |     0.26189  |       0.375763 |  86.5168   |

## Inputs: 250000, Queries 500

| solution           |   setup_time |   preproc_time |   run_time |
|:-------------------|-------------:|---------------:|-----------:|
| solution-pl        |     0.275365 |       0.13927  |    1.86546 |
| solution-aron-mark |     0.272531 |       0.136027 |    1.87257 |
| solution-flask     |     0.267791 |       1.00911  |    2.17857 |
| solution-1-flask   |     0.272204 |       1.00919  |   25.3504  |

## Inputs: 1000000, Queries 1000

| solution           |   setup_time |   preproc_time |   run_time |
|:-------------------|-------------:|---------------:|-----------:|
| solution-pl        |     0.29583  |       0.213627 |    12.1626 |
| solution-aron-mark |     0.269451 |       0.234039 |    12.8466 |
| solution-flask     |     0.262198 |       1.00901  |    15.9317 |