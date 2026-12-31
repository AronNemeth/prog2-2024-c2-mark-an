# 2026-12-31

## Inputs: 1000, Queries 20

| solution           |   setup_time |   preproc_time |   run_time |
|:-------------------|-------------:|---------------:|-----------:|
| solution-flask     |     2.97855  |       1.05441  |   0.074854 |
| solution-1-flask   |     0.339788 |       1.00943  |   0.176065 |
| solution-aron-mark |     0.334599 |       0.130371 |   0.191224 |
| solution-pl        |     5.58867  |       0.135614 |   0.199804 |
| solution-1         |     6.21913  |       1e-06    |   0.438057 |
| solution-2         |     0.331122 |       0.42693  |   0.611831 |

## Inputs: 10000, Queries 50

| solution           |   setup_time |   preproc_time |   run_time |
|:-------------------|-------------:|---------------:|-----------:|
| solution-flask     |     0.328013 |       1.00932  |   0.163858 |
| solution-pl        |     0.331327 |       0.133003 |   0.28773  |
| solution-aron-mark |     0.331729 |       0.132434 |   0.288431 |
| solution-1-flask   |     0.335769 |       1.0093   |   0.530235 |
| solution-2         |     0.329795 |       0.407507 |   9.78158  |

## Inputs: 50000, Queries 200

| solution           |   setup_time |   preproc_time |   run_time |
|:-------------------|-------------:|---------------:|-----------:|
| solution-flask     |     0.332556 |       1.00933  |   0.726038 |
| solution-aron-mark |     0.337729 |       0.138355 |   0.832256 |
| solution-pl        |     0.335891 |       0.140892 |   0.838786 |
| solution-1-flask   |     0.334019 |       1.0094   |   3.9705   |

## Inputs: 250000, Queries 500

| solution           |   setup_time |   preproc_time |   run_time |
|:-------------------|-------------:|---------------:|-----------:|
| solution-pl        |     0.332989 |       0.165265 |    2.71061 |
| solution-aron-mark |     0.328931 |       0.166488 |    2.7472  |
| solution-flask     |     0.329062 |       1.0095   |    3.24817 |

## Inputs: 1000000, Queries 1000

| solution           |   setup_time |   preproc_time |   run_time |
|:-------------------|-------------:|---------------:|-----------:|
| solution-pl        |     0.330823 |       0.242416 |    16.3065 |
| solution-aron-mark |     0.347645 |       0.243934 |    16.793  |