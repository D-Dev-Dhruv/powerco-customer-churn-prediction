# PowerCo Customer Churn Prediction

PowerCo is an energy company that sells gas and electricity to small and medium-sized businesses. It
is losing customers and thinks price could be the reason. This project looks at which customers leave,
builds a model to predict churn, and tests whether price is the main driver.

This was done as part of the BCG X Data Science Job Simulation on Forage. PowerCo is the client in the
simulation. This is not work done for BCG.

## Main findings

- About 9.7% of 14,606 customers churned.
- **Price does not look like the main driver.** A Random Forest scores about the same without any price
  features (ROC-AUC 0.69) as with them (0.68). With only price features it scores 0.56, close to random
  guessing (0.50). Logistic regression shows the same pattern.
- Margin, consumption and contract timing are more useful for predicting churn.
- Newer customers leave more often: 13.5% churn after 3 years, compared with 7.1% after 6 years.

![Model comparison](images/model_comparison.png)

![Churn by tenure](images/churn_by_tenure.png)

## Model results

Random Forest on a test set of 3,652 customers:

| Cutoff | Precision | Recall | Customers flagged |
|---|---|---|---|
| 0.50 (default) | 0.78 | 0.08 | 36 |
| 0.20 | 0.25 | 0.34 | 483 |
| 0.15 | 0.21 | 0.51 | 875 |

The test ROC-AUC is 0.70. The model is better than guessing, but it is not ready for a real campaign. At
the default cutoff it misses most of the customers who leave. A lower cutoff finds more of them but also
flags more customers who would have stayed.

## Notebooks

| Notebook | What it does |
|---|---|
| [01_data_cleaning_and_eda.ipynb](01_data_cleaning_and_eda.ipynb) | Checks and cleans the data, and explores who churns |
| [02_feature_engineering.ipynb](02_feature_engineering.ipynb) | Builds price, consumption, tenure and contract features |
| [03_churn_modeling.ipynb](03_churn_modeling.ipynb) | Trains and compares models, and tests the effect of price |

## How to run

The data comes from the BCG X Data Science simulation on [Forage](https://www.theforage.com). These files
are in the `data` folder:

| File | What it is |
|---|---|
| `client_data.csv` | Customer data and the churn label |
| `price_data.csv` | Monthly prices for 2015 |
| `clean_data_after_eda.csv` | Cleaned file provided for the feature engineering task |
| `data_for_predictions.csv` | Features provided for the modeling task, used only for comparison |
| `data_for_modeling.csv` | My features, created by notebook 02 |

Install the packages (I used Python 3.12) and run the notebooks in order:

```bash
pip install -r requirements.txt
jupyter notebook
```

## Limitations

- Price data only covers 2015, so longer price trends are not visible.
- Margin features may partly reflect price, so the effect of price can't be fully separated.
- The results show which features help predict churn, not what causes it.
