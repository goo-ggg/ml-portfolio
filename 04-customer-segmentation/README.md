# Customer Segmentation
Groups mall customers into five segments and tests whether the segments are stable.

## Results
| Check | Value |
|---|---|
| Clusters | 5 |
| Silhouette | 0.555 |
| Bootstrap stability (ARI, 100 runs) | **0.972** |
| Agreement with hierarchical clustering | 0.942 |
| Agreement with Gaussian mixture | 0.956 |

## Key findings
- Five segments: VIP, Young Spenders, Average, Careful Rich and Budget.
- Adding age made the clusters less clear (best silhouette 0.427 against 0.555).
- Careful Rich customers earn as much as VIPs but spend far less, so they are the main opportunity to test.

![choose k](images/choose_k.png)

![segments](images/segments.png)

## Run it
```bash
pip install -r requirements.txt
jupyter notebook notebook.ipynb
```

## Data
Mall Customers, a public teaching dataset of 200 customers.
