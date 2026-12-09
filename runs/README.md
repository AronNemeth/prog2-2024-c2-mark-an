# 2026-12-09

## Inputs: 1000, Queries 20

| solution           |   setup_time |   preproc_time |   run_time |
|:-------------------|-------------:|---------------:|-----------:|
| solution-flask     |     0.339806 |       1.01107  |   0.054302 |
| solution-1-flask   |     1.04909  |       1.19503  |   0.156739 |
| solution-pl        |     5.45282  |       0.134769 |   0.180314 |
| solution-aron-mark |     0.347759 |       0.134328 |   0.185287 |
| solution-1         |     6.33797  |       1e-06    |   0.416613 |
| solution-2         |     0.344944 |       0.45034  |   1.54179  |

## Inputs: 10000, Queries 50

| solution           |   setup_time |   preproc_time |   run_time |
|:-------------------|-------------:|---------------:|-----------:|
| solution-flask     |     0.342223 |       1.01087  |   0.12594  |
| solution-aron-mark |     0.363365 |       0.134113 |   0.248954 |
| solution-pl        |     0.333539 |       0.13233  |   0.254957 |
| solution-1-flask   |     0.36816  |       1.0117   |   0.492587 |
| solution-2         |     0.323994 |       0.423191 |   1.95489  |

## Inputs: 50000, Queries 200

| solution           |   setup_time |   preproc_time |   run_time |
|:-------------------|-------------:|---------------:|-----------:|
| solution-flask     |     0.341376 |       1.01119  |   0.571915 |
| solution-pl        |     0.338901 |       0.138077 |   0.670742 |
| solution-aron-mark |     0.337329 |       0.142311 |   0.685273 |
| solution-1-flask   |     0.350371 |       1.01128  |   3.54152  |
| solution-2         |     0.342021 |       0.482511 |  15.2484   |

## Inputs: 250000, Queries 500

| solution           |   setup_time |   preproc_time |   run_time |
|:-------------------|-------------:|---------------:|-----------:|
| solution-pl        |     0.349226 |       0.1676   |    2.29656 |
| solution-aron-mark |     0.337206 |       0.165095 |    2.29938 |
| solution-flask     |     0.322641 |       1.01121  |    2.71655 |

## Inputs: 1000000, Queries 1000

| solution           |   setup_time |   preproc_time |   run_time |
|:-------------------|-------------:|---------------:|-----------:|
| solution-aron-mark |     0.345154 |       0.250513 |    15.6159 |
| solution-pl        |     0.32726  |       0.239964 |    15.7729 |
| solution-flask     |     0.310996 |       1.01089  |    20.4116 |