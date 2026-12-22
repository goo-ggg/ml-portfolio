# SMS Spam Detection
An NLP filter that catches spam while rarely blocking real messages.

## Results
| Metric (test set, 1,035 messages) | Value |
|---|---|
| Spam caught | **94.7%** (124 of 131) |
| Real messages blocked | 0.66% (6 of 904) |
| Spam F1 | 0.950 |

The target was at most 0.2% of real messages blocked. It held on the training folds but not on the test set, and the notebook explains why.

## Key findings
- 403 duplicate messages were removed before splitting, to avoid leakage.
- Character n-grams improved F1 from 0.947 to 0.967 in cross-validation.
- 82% of spam contains a long number, against 0.3% of real messages.

![length](images/length.png)

![pr curve](images/pr_curve.png)

![top words](images/top_words.png)

## Run it
```bash
pip install -r requirements.txt
jupyter notebook notebook.ipynb
```

## Data
[UCI SMS Spam Collection](https://archive.ics.uci.edu/dataset/228/sms+spam+collection), 5,574 messages. Some spam messages contain adult language.
