# Bike Demand Forecasting
Forecasts bike rentals one day ahead and compares the model with simple rules.

## Results
| Method (last 90 days) | MAE (bikes per day) |
|---|---|
| **Random Forest** | **762** |
| Same as yesterday | 948 |
| 7-day average | 1,026 |
| Same day last week | 1,450 |

That is 19.6% better than the best simple rule.

## Key findings
- Predicting the ratio to the recent average lets a tree model follow growing demand.
- `casual` and `registered` were dropped because they add up to the target.
- The largest errors are Hurricane Sandy, Thanksgiving and Christmas Eve.
- The model uses same-day actual weather, so real-life errors would be somewhat larger.

![trend](images/trend.png)

![forecast](images/forecast.png)

## Run it
```bash
pip install -r requirements.txt
jupyter notebook notebook.ipynb
```

## Data
[UCI Bike Sharing](https://archive.ics.uci.edu/dataset/275/bike+sharing+dataset), Washington D.C., 2011-2012, in the version from [interpretable-ml-book](https://github.com/christophM/interpretable-ml-book).
