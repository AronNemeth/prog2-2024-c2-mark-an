# 2026-12-30

## Inputs: 1000, Queries 20

| solution           |   setup_time |   preproc_time |   run_time |
|:-------------------|-------------:|---------------:|-----------:|
| solution-flask     |     1.5516   |       1.1019   |   0.108898 |
| solution-pl        |     6.23332  |       0.168228 |   0.257203 |
| solution-aron-mark |     0.436789 |       0.169896 |   0.259505 |
| solution-1-flask   |     0.457194 |       1.01055  |   0.281757 |
| solution-1         |     8.07359  |       1e-06    |   0.595291 |
| solution-2         |     0.435087 |       0.531889 |   0.789286 |

## Inputs: 10000, Queries 50

| solution           |   setup_time |   preproc_time |   run_time |
|:-------------------|-------------:|---------------:|-----------:|
| solution-flask     |     0.429165 |       1.0105   |   0.229154 |
| solution-pl        |     0.422261 |       0.167197 |   0.384214 |
| solution-aron-mark |     0.424339 |       0.170786 |   0.385203 |
| solution-1-flask   |     0.446706 |       1.01094  |   0.802776 |
| solution-2         |     0.427152 |       0.506463 |  12.8492   |

## Inputs: 50000, Queries 200

| solution           |   setup_time |   preproc_time |   run_time |
|:-------------------|-------------:|---------------:|-----------:|
| solution-flask     |     0.481695 |       1.01091  |    1.02896 |
| solution-aron-mark |     0.427397 |       0.177734 |    1.14228 |
| solution-pl        |     0.437356 |       0.174799 |    1.15988 |
| solution-1-flask   |     0.442811 |       1.01093  |    5.49224 |

## Inputs: 250000, Queries 500

| solution           |   setup_time |   preproc_time |   run_time |
|:-------------------|-------------:|---------------:|-----------:|
| solution-pl        |     0.42683  |       0.208115 |    3.64546 |
| solution-aron-mark |     0.457429 |       0.220793 |    3.70835 |
| solution-flask     |     0.434934 |       1.01263  |    4.55614 |