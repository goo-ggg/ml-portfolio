# House Price Prediction
Predicts California house prices and measures how much location adds to the model.

## Results
| Metric (test set) | Value |
|---|---|
| MAE | **$27,275** |
| R² | 0.822 |
| Baseline MAE (always the median) | $76,943 |

## Key findings
- Adding location cut the best model's cross-validation error from about $43k to $27k.
- 992 rows had prices capped at $500,001. They were removed, so the model is valid only below $500k.
- The model underestimates expensive districts: by about $72k on average in the $400-500k band.

![price map](images/price_map.png)

![location effect](images/location_effect.png)

![error analysis](images/error_analysis.png)

## Run it
```bash
pip install -r requirements.txt
jupyter notebook notebook.ipynb
```

## Data
California housing data from the 1990 US census, 20,640 districts, copied from [ageron/handson-ml2](https://github.com/ageron/handson-ml2).
