# Marketing Budget Analysis

How should a marketing budget be split across Web, Catalog and Store when next quarter's budget is cut by 20%?

This project answers that question with an end-to-end analysis of customer purchase data: data cleaning, a leakage-safe train/test split, two budget-allocation scenarios, seven exploratory charts, a machine-learning model that predicts purchases per customer, and a six-page Power BI dashboard that presents the findings. The notebook and the dashboard are written in Vietnamese.

## What is in this repository

| File | What it is |
|---|---|
| `marketing_budget_optimization.ipynb` | The full analysis in Python, with outputs and charts saved in the notebook so it renders on GitHub |
| `marketing_budget_optimization.pbix` | The Power BI report built on the same data (open it with Power BI Desktop) |
| `requirements.txt` | Python packages needed to re-run the notebook |

## Data

[Customer Personality Analysis](https://www.kaggle.com/datasets/imakash3011/customer-personality-analysis) from Kaggle: 2,240 customers and 29 columns covering demographics, income, spending by product, campaign responses and purchases per channel. The data is not stored in this repository; the notebook downloads it automatically with `kagglehub`.

The dataset has no advertising cost per channel, no revenue or profit per channel and no transaction dates. For that reason the three purchase channels (Web, Catalog, Store) are used as a proxy for output, and the budget is normalised: 100 points today, 80 points next quarter.

## Approach

1. **Clean** the data: check missing values, duplicate IDs and negative counts, derive `Age` and `TenureDays`, and remove 3 customers with impossible birth years (1893, 1899, 1900), leaving 2,237 customers.
2. **Split** customers 80/20 into train and test. Everything that is learned (budget shares, the median used to fill missing income, the models) comes from the training set only; the test set is used only for evaluation.
3. **Compare two scenarios** for the 80-point budget: **A** splits it equally, **B** splits it in proportion to each channel's share of purchases.
4. **Explore** the data with seven charts: grouped bars, stacked bars, histogram, box plot, scatter plot, waterfall and a correlation heatmap. Each chart has a short takeaway computed from the data.
5. **Predict** purchases per customer for each channel with a Random Forest inside a scikit-learn `Pipeline` (median imputation, one-hot encoding), compared with a "predict the mean" baseline using MAE and RMSE.
6. **Explain** the model with permutation importance on the test set.
7. **Recommend**, with the assumptions and limits stated.

## Key results

Historical purchases across all customers:

| Channel | Purchases | Share |
|---|---|---|
| Web | 9,143 | 32.6% |
| Catalog | 5,956 | 21.2% |
| Store | 12,962 | 46.2% |

Budget scenarios (80 points in total):

| Channel | A: equal split | B: proportional to purchases |
|---|---|---|
| Web | 26.67 | 26.00 |
| Catalog | 26.67 | 16.95 |
| Store | 26.67 | 37.05 |

Scenario B shows +9.5% expected purchases on the training set and +9.2% on the test set. The notebook points out that this gain follows from the formula (it only depends on how unequal the channel shares are), so it is **not** evidence that B spends money more efficiently.

Purchase prediction on the test set (lower is better):

| Channel | Baseline MAE | Random Forest MAE | Improvement |
|---|---|---|---|
| Web | 2.243 | 1.558 | 30.5% |
| Catalog | 2.302 | 1.191 | 48.3% |
| Store | 2.741 | 1.496 | 45.4% |
| All 3 channels | 6.422 | 2.826 | 56.0% |

Income is the most important feature for all three channels, followed by customer tenure and the number of children at home (permutation importance, which shows what the model relies on, not what causes purchases).

## Conclusion

The data is not enough to prove that scenario B is optimal. It would cut the Catalog budget by 36% even though 73.8% of customers have bought through Catalog, and it assumes returns scale linearly with budget, which the data cannot test. The recommendation is to keep the equal split (A) as the reference and run B as a small, measured experiment while tracking purchases, cost and revenue per channel.

## Power BI dashboard

Six pages: Overview, Behaviour by channel, Campaign response, Budget scenarios, Prediction model, and Recommendations and limits. It includes slicers, KPI cards, a donut chart, clustered and stacked bars, a scatter plot, a waterfall chart and a scenario table. Open `marketing_budget_optimization.pbix` in Power BI Desktop.

## Run the notebook

Developed with Python 3.13.

```bash
git clone https://github.com/qtan1401/MarketingBudget---Analysis.git
cd MarketingBudget---Analysis
pip install -r requirements.txt
jupyter notebook marketing_budget_optimization.ipynb
```

The first run downloads the dataset from Kaggle. To use your own copy of `marketing_campaign.csv`, set the `CSV_PATH` environment variable to its path. Random seeds are fixed (`SEED = 42`), so results are reproducible.

## Tools

Python, pandas, NumPy, scikit-learn, Matplotlib, Seaborn, Jupyter, Power BI.

## Credits

Dataset: [Customer Personality Analysis](https://www.kaggle.com/datasets/imakash3011/customer-personality-analysis) on Kaggle. Check the dataset page for its terms of use.
