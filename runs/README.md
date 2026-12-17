# 2026-12-17

## Inputs: 1000, Queries 20

| solution           |   setup_time |   preproc_time |   run_time |
|:-------------------|-------------:|---------------:|-----------:|
| solution-flask     |     1.67799  |       1.06781  |   0.102443 |
| solution-aron-mark |     0.442227 |       0.170172 |   0.258405 |
| solution-pl        |     6.57181  |       0.175434 |   0.26167  |
| solution-1-flask   |     0.44823  |       1.01106  |   0.269718 |
| solution-1         |     7.61181  |       1e-06    |   0.616388 |
| solution-2         |     0.446254 |       0.562002 |   1.00838  |

## Inputs: 10000, Queries 50

| solution           |   setup_time |   preproc_time |   run_time |
|:-------------------|-------------:|---------------:|-----------:|
| solution-flask     |     0.445596 |       1.01067  |   0.233318 |
| solution-aron-mark |     0.438806 |       0.17374  |   0.394341 |
| solution-pl        |     0.468695 |       0.215168 |   0.434491 |
| solution-1-flask   |     0.440428 |       1.01101  |   0.804985 |
| solution-2         |     0.436639 |       0.53772  |   4.83569  |

## Inputs: 50000, Queries 200

| solution           |   setup_time |   preproc_time |   run_time |
|:-------------------|-------------:|---------------:|-----------:|
| solution-flask     |     0.430519 |       1.01076  |    1.00754 |
| solution-pl        |     0.465489 |       0.182647 |    1.14534 |
| solution-aron-mark |     0.438409 |       0.181168 |    1.15271 |
| solution-1-flask   |     0.449109 |       1.01089  |    5.55107 |

## Inputs: 250000, Queries 500

| solution           |   setup_time |   preproc_time |   run_time |
|:-------------------|-------------:|---------------:|-----------:|
| solution-pl        |     0.449758 |       0.212195 |    3.65658 |
| solution-aron-mark |     0.443248 |       0.247531 |    3.69575 |
| solution-flask     |     0.440767 |       1.01108  |    4.49769 |