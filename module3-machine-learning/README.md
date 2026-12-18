# Module 3 — Machine Learning Coding Assignment

The four notebooks adapt the instructor's starter code, use 100+ observations per part and include saved outputs from successful Python execution. The dataset source is also cited in the relevant code cell. The notebooks can be opened in Google Colab; **Runtime → Run all** re-executes the code. The data-loading cell reads the original public CSV directly, selecting only the fields needed for each model. The national aggregate housing-sales snapshot is included to make the forecast reproducible.

| Exercise | Notebook | Source records | Main result |
|---|---|---:|---|
| 1. Linear regression | [House price prediction](house_price_prediction.ipynb) | 1,460 | 2,000 sq ft Downtown (OldTown alias): $166,393.08 |
| 2. Logistic regression | [Customer churn prediction](customer_churn_prediction.ipynb) | 3,333 | Example churn probability 87.3%, classified at risk |
| 3. K-means | [Customer segmentation](customer_segmentation.ipynb) | 2,240 | K=2 justified using the elbow; 2,237 valid customer assignments |
| Extra credit | [Housing demand forecasting](housing_demand_forecasting.ipynb) | 180 | Six monthly forecasts of new-home-sales demand proxy |

## Data sources

- [Ames Housing training dataset](https://github.com/djeada/Kaggle-House-Prices/blob/main/data/train.csv) — selected square footage, neighborhood and sale price fields. OldTown is explicitly renamed Downtown for the requested classroom example.
- [Telecom churn dataset](https://github.com/nicknochnack/Pandasin20Minutes/blob/master/telco_churn.csv) — selected usage, charges, account length, state, support calls and churn. Missing labels are excluded; numerical gaps are imputed using training medians.
- [Marketing analytics dataset](https://github.com/YuehHanChen/Marketing_Analytics/blob/main/marketing_data.csv) — selected spending, purchase counts, year of birth, enrollment date and country; age is approximated at the historical reference year.
- [FRED HSN1F, U.S. Census Bureau and HUD](https://fred.stlouisfed.org/data/HSN1F) — 180 consecutive observations from Nov 2011 through Oct 2026, in thousands of homes at a seasonally adjusted annual rate.

The aggregate FRED CSV in `data/` is a fixed snapshot. Other raw datasets are referenced at their original public sources rather than republished. Customer segment outputs identify rows only by a new sequential record number and cluster label; they do not export ages, spending, service details, or original customer IDs.

## Generated outputs

- [Elbow plot](results/elbow_plot.png)
- [Customer segment assignments](results/customer_segments.csv)
- [Cluster summary](results/cluster_summary.csv)
- [Six-month demand forecast](results/housing_demand_forecast.csv)
- [Demand forecast chart](results/housing_demand_forecast.png)

The notebooks also include held-out evaluation, printed coefficients and their interpretation, and practical business implications. This is an educational analysis of historical datasets, not a live valuation or business decision system.
