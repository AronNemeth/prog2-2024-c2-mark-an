# 2026-12-25

## Inputs: 1000, Queries 20

| solution           |   setup_time |   preproc_time |   run_time |
|:-------------------|-------------:|---------------:|-----------:|
| solution-flask     |     1.03198  |       1.05054  |   0.04884  |
| solution-1-flask   |     0.291533 |       1.01081  |   0.134621 |
| solution-aron-mark |     0.266888 |       0.10331  |   0.149562 |
| solution-pl        |     4.4821   |       0.109453 |   0.157163 |
| solution-1         |     5.00873  |       0        |   0.33848  |
| solution-2         |     0.273149 |       0.341424 |   0.461156 |

## Inputs: 10000, Queries 50

| solution           |   setup_time |   preproc_time |   run_time |
|:-------------------|-------------:|---------------:|-----------:|
| solution-flask     |     0.279405 |       1.01055  |   0.19085  |
| solution-pl        |     0.26879  |       0.104887 |   0.207119 |
| solution-aron-mark |     0.268968 |       0.135878 |   0.226951 |
| solution-1-flask   |     0.265821 |       1.00918  |   0.390907 |
| solution-2         |     0.26764  |       0.429415 |   1.6892   |

## Inputs: 50000, Queries 200

| solution           |   setup_time |   preproc_time |   run_time |
|:-------------------|-------------:|---------------:|-----------:|
| solution-flask     |     0.257082 |       1.00894  |   0.457187 |
| solution-pl        |     0.271866 |       0.110836 |   0.52704  |
| solution-aron-mark |     0.284127 |       0.115696 |   0.549107 |
| solution-1-flask   |     0.288949 |       1.00927  |   2.87291  |
| solution-2         |     0.268554 |       0.371829 |  19.5654   |

## Inputs: 250000, Queries 500

| solution           |   setup_time |   preproc_time |   run_time |
|:-------------------|-------------:|---------------:|-----------:|
| solution-pl        |     0.265611 |       0.14442  |    1.8799  |
| solution-aron-mark |     0.270283 |       0.137514 |    1.90681 |
| solution-flask     |     0.264471 |       1.00907  |    2.24345 |
| solution-1-flask   |     0.273181 |       1.00925  |   25.779   |

## Inputs: 1000000, Queries 1000

| solution           |   setup_time |   preproc_time |   run_time |
|:-------------------|-------------:|---------------:|-----------:|
| solution-aron-mark |     0.297155 |       0.216608 |    13.0141 |
| solution-pl        |     0.285416 |       0.270244 |    13.3253 |
| solution-flask     |     0.284445 |       1.00938  |    16.6256 |