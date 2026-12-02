# 2026-12-02

## Inputs: 1000, Queries 20

| solution           |   setup_time |   preproc_time |   run_time |
|:-------------------|-------------:|---------------:|-----------:|
| solution-flask     |     0.387603 |       1.00863  |   0.080601 |
| solution-pl        |     6.18647  |       0.153099 |   0.221146 |
| solution-aron-mark |     0.381889 |       0.151634 |   0.223262 |
| solution-1-flask   |     1.09853  |       1.0929   |   0.225486 |
| solution-1         |     6.74441  |       1e-06    |   0.590824 |
| solution-2         |     0.387278 |       0.527536 |   0.930818 |

## Inputs: 10000, Queries 50

| solution           |   setup_time |   preproc_time |   run_time |
|:-------------------|-------------:|---------------:|-----------:|
| solution-flask     |     0.38925  |       1.0093   |   0.189609 |
| solution-aron-mark |     0.399375 |       0.154676 |   0.329463 |
| solution-pl        |     0.397904 |       0.155055 |   0.335195 |
| solution-1-flask   |     0.394171 |       1.00909  |   0.70592  |
| solution-2         |     0.391126 |       0.485912 |   3.6264   |

## Inputs: 50000, Queries 200

| solution           |   setup_time |   preproc_time |   run_time |
|:-------------------|-------------:|---------------:|-----------:|
| solution-flask     |     0.391368 |        1.00928 |   0.982974 |
| solution-aron-mark |     0.397775 |        0.16354 |   1.04391  |
| solution-pl        |     0.386298 |        0.16382 |   1.06799  |
| solution-1-flask   |     0.396135 |        1.00903 |   5.69019  |

## Inputs: 250000, Queries 500

| solution           |   setup_time |   preproc_time |   run_time |
|:-------------------|-------------:|---------------:|-----------:|
| solution-aron-mark |     0.390479 |       0.19497  |    3.93748 |
| solution-pl        |     0.393819 |       0.196664 |    3.94562 |
| solution-flask     |     0.390365 |       1.00899  |    4.36745 |