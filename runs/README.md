# 2026-12-05

## Inputs: 1000, Queries 20

| solution           |   setup_time |   preproc_time |   run_time |
|:-------------------|-------------:|---------------:|-----------:|
| solution-flask     |     0.408174 |       1.0099   |   0.071391 |
| solution-1-flask   |     1.58156  |       1.04451  |   0.184876 |
| solution-aron-mark |     0.367779 |       0.140914 |   0.20548  |
| solution-pl        |     7.12571  |       0.148005 |   0.207724 |
| solution-1         |     8.16905  |       1e-06    |   0.465815 |
| solution-2         |     0.380744 |       0.544965 |   0.668559 |

## Inputs: 10000, Queries 50

| solution           |   setup_time |   preproc_time |   run_time |
|:-------------------|-------------:|---------------:|-----------:|
| solution-flask     |     0.377769 |       1.00991  |   0.169089 |
| solution-pl        |     0.401094 |       0.142102 |   0.299746 |
| solution-aron-mark |     0.378233 |       0.144245 |   0.301386 |
| solution-1-flask   |     0.386155 |       1.00985  |   0.552115 |
| solution-2         |     0.373511 |       0.468652 |   1.71334  |

## Inputs: 50000, Queries 200

| solution           |   setup_time |   preproc_time |   run_time |
|:-------------------|-------------:|---------------:|-----------:|
| solution-flask     |     0.340959 |       1.00968  |   0.757504 |
| solution-aron-mark |     0.369712 |       0.152038 |   0.846212 |
| solution-pl        |     0.377228 |       0.152311 |   0.897099 |
| solution-1-flask   |     0.376606 |       1.00975  |   4.00901  |
| solution-2         |     0.388041 |       0.49886  |  21.8882   |

## Inputs: 250000, Queries 500

| solution           |   setup_time |   preproc_time |   run_time |
|:-------------------|-------------:|---------------:|-----------:|
| solution-pl        |     0.347929 |       0.1727   |    2.78052 |
| solution-aron-mark |     0.341944 |       0.167709 |    2.8636  |
| solution-flask     |     0.366083 |       1.00947  |    3.37244 |

## Inputs: 1000000, Queries 1000

| solution           |   setup_time |   preproc_time |   run_time |
|:-------------------|-------------:|---------------:|-----------:|
| solution-pl        |     0.342591 |       0.249425 |    17.2166 |
| solution-aron-mark |     0.383346 |       0.259462 |    17.6621 |