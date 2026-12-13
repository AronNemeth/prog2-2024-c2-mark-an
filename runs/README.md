# 2026-12-13

## Inputs: 1000, Queries 20

| solution           |   setup_time |   preproc_time |   run_time |
|:-------------------|-------------:|---------------:|-----------:|
| solution-flask     |     0.256567 |       1.00851  |   0.045108 |
| solution-1-flask   |     0.639121 |       1.06264  |   0.126195 |
| solution-pl        |     3.95523  |       0.100166 |   0.136764 |
| solution-aron-mark |     0.25499  |       0.099643 |   0.138156 |
| solution-1         |     4.35914  |       1e-06    |   0.323979 |
| solution-2         |     0.252833 |       0.329556 |   0.464288 |

## Inputs: 10000, Queries 50

| solution           |   setup_time |   preproc_time |   run_time |
|:-------------------|-------------:|---------------:|-----------:|
| solution-flask     |     0.255862 |       1.00843  |   0.129583 |
| solution-aron-mark |     0.254909 |       0.10284  |   0.193487 |
| solution-pl        |     0.258281 |       0.102949 |   0.200011 |
| solution-1-flask   |     0.262296 |       1.00881  |   0.361752 |
| solution-2         |     0.255898 |       0.3219   |   1.27381  |

## Inputs: 50000, Queries 200

| solution           |   setup_time |   preproc_time |   run_time |
|:-------------------|-------------:|---------------:|-----------:|
| solution-flask     |     0.250708 |       1.00855  |   0.423763 |
| solution-aron-mark |     0.255138 |       0.109124 |   0.523026 |
| solution-pl        |     0.252751 |       0.103823 |   0.528273 |
| solution-1-flask   |     0.257525 |       1.00857  |   2.86743  |
| solution-2         |     0.253122 |       0.353643 |  93.0357   |

## Inputs: 250000, Queries 500

| solution           |   setup_time |   preproc_time |   run_time |
|:-------------------|-------------:|---------------:|-----------:|
| solution-aron-mark |     0.256754 |       0.134668 |    1.81044 |
| solution-pl        |     0.247461 |       0.132221 |    2.07538 |
| solution-flask     |     0.257031 |       1.00844  |    2.12761 |
| solution-1-flask   |     0.262866 |       1.00847  |   24.7002  |

## Inputs: 1000000, Queries 1000

| solution           |   setup_time |   preproc_time |   run_time |
|:-------------------|-------------:|---------------:|-----------:|
| solution-pl        |     0.257002 |       0.234421 |    11.7467 |
| solution-aron-mark |     0.255987 |       0.180198 |    12.1933 |
| solution-flask     |     0.253718 |       1.00855  |    15.3267 |