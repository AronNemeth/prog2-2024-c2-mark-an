# 2027-01-02

## Inputs: 1000, Queries 20

| solution           |   setup_time |   preproc_time |   run_time |
|:-------------------|-------------:|---------------:|-----------:|
| solution-flask     |     1.14904  |       1.07841  |   0.047801 |
| solution-1-flask   |     0.311227 |       1.00848  |   0.159989 |
| solution-pl        |     2.27628  |       0.121494 |   0.163085 |
| solution-aron-mark |     0.79389  |       0.118202 |   0.164243 |
| solution-1         |     5.27474  |       1e-06    |   0.411265 |
| solution-2         |     4.01925  |       0.397207 |   0.922277 |

## Inputs: 10000, Queries 50

| solution           |   setup_time |   preproc_time |   run_time |
|:-------------------|-------------:|---------------:|-----------:|
| solution-flask     |     0.308235 |       1.00822  |   0.124274 |
| solution-aron-mark |     0.303484 |       0.120394 |   0.240145 |
| solution-pl        |     0.304952 |       0.121414 |   0.241754 |
| solution-1-flask   |     0.310649 |       1.00831  |   0.530272 |
| solution-2         |     0.304245 |       0.38058  |   2.30192  |

## Inputs: 50000, Queries 200

| solution           |   setup_time |   preproc_time |   run_time |
|:-------------------|-------------:|---------------:|-----------:|
| solution-flask     |     0.307989 |       1.00875  |   0.67354  |
| solution-pl        |     0.306231 |       0.130037 |   0.734993 |
| solution-aron-mark |     0.309327 |       0.130147 |   0.744473 |
| solution-1-flask   |     0.314859 |       1.00805  |   3.98498  |
| solution-2         |     0.303295 |       0.410958 | 213.308    |

## Inputs: 250000, Queries 500

| solution           |   setup_time |   preproc_time |   run_time |
|:-------------------|-------------:|---------------:|-----------:|
| solution-aron-mark |     0.310581 |       0.157302 |    3.37615 |
| solution-pl        |     0.311526 |       0.158847 |    3.3909  |
| solution-flask     |     0.309733 |       1.00838  |    3.50123 |