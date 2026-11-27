# SmartCart Customer Segmentation

This Dublin City University machine learning project groups 2,240 customers using four features: total spending, purchase count, days since the last purchase, and monthly website visits. It explores how purchase recency can help distinguish customers with similar spending patterns and guide retention offers.

## Run the notebook

Keep `SmartCart_Segmentation_final(2).ipynb` and `smartcart_customers.csv` in the same directory. From that directory, run the following commands in a Python 3 environment.

```bash
python -m pip install jupyterlab pandas scikit-learn matplotlib
python -m jupyterlab "SmartCart_Segmentation_final(2).ipynb"
```

Select the Python kernel and choose **Run → Run All Cells** to reproduce the analysis, plots and customer profiles.

## Methods and results

The notebook splits the data into 1,792 training customers and 448 test customers using random seed 42. It fits the scaler on the training set and evaluates all four methods on the same scaled test features. Higher silhouette scores indicate better-separated clusters.

| Method | Test silhouette |
| --- | ---: |
| K-means | 0.323 |
| Ward agglomerative clustering | 0.313 |
| Spending-only baseline | 0.191 |
| Gaussian mixture model | 0.175 |

Two clusters achieved the highest training silhouette. The project uses three because they distinguish two lower-spending groups whose median times since the last purchase were 23 and 74 days. PCA provides a two-dimensional view of the clusters.

## Retention recommendations

The notebook applies thresholds learned from the training data to individual customers.

| Suggested action | Eligibility | Test customers |
| --- | --- | ---: |
| Win-back offer | Total spending of at least 1,033 and last purchase at least 73 days ago | 41 |
| Loyalty reward | At least 18 purchases and last purchase within 24 days | 26 |
| General product recommendation | All other customers | 381 |

The dataset contains no observed churn or follow-up campaign outcomes. Measuring whether these offers improve retention would require subsequent purchase data and a controlled campaign.
