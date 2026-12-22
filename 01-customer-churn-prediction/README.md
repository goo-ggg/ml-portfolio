# Customer Churn Prediction
Predicts which telecom customers will leave, then picks the decision threshold that costs the business least.

## Results
| Metric (test set, 1,409 customers) | Value |
|---|---|
| ROC-AUC | 0.844 |
| Churners caught | 78.6% |
| Cost vs doing nothing | **-16.4%** ($187,000 to $156,300) |

Cost assumptions: $50 per offer, $500 per lost customer, 40% of offers work. Change them at the top of section 5.

## Key findings
- Customers on monthly contracts leave far more often (43%) than those on two-year contracts (3%).
- The first six months are the riskiest: 53% of customers in that group left.
- Moving the threshold from 0.50 to 0.27 saved more money without changing the model.

![churn drivers](images/churn_drivers.png)

![cost analysis](images/cost_analysis.png)

## Run it
```bash
pip install -r requirements.txt
jupyter notebook notebook.ipynb
```

## Data
[IBM Telco Customer Churn](https://github.com/IBM/telco-customer-churn-on-icp4d), 7,043 customers. This is an IBM sample dataset about a fictional company.
