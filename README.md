# Predicting hourly bike rental demand in Washington, D.C.

**Boston University · Questrom School of Business · BA810 · A1 Team 7**

How many bikes will riders rent across Washington, D.C., in a given hour? We compared 17 models and benchmarks to see how well calendar and weather data could support staffing and bike availability decisions.

Our best model combined two boosted tree models. On 3,464 held-out hours, its predictions were off by **54 rentals per hour on average** in absolute terms. The biggest challenge was rush hour, when the model tended to underestimate demand.

[View the analysis notebook](<BA810 Team7 Predicting Bike Rental Demand in Washington DC(1).ipynb>) · [Explore the hourly data](<hour(1).csv>)

## What the hourly patterns tell us

- **Workdays have two rush periods.** In the training data, workday rentals averaged 435 at 8 a.m. and 482 at 5 p.m. On weekends and holidays, the busiest hour was 1 p.m., averaging 343 rentals.
- **The model missed part of the rush.** Across all test days, actual demand exceeded predictions by an average of 89 rentals at 8 a.m. and 95 at 5 p.m. Hour of day was also the most important predictor in the permutation analysis.
- **The busiest hours deserve a separate planning check.** Operators could test whether reserving extra capacity around commute times reduces shortages. Station-level trip and inventory data would be needed to decide where to move bikes.

## Model performance

We selected the model with the lowest mean root mean squared error (RMSE) across five chronological validation folds. The table shows selected results from Section 5.1 of the notebook. Lower values indicate smaller errors, measured in rentals per hour.

| Model | Mean validation RMSE | Test RMSE | Test mean absolute error |
| --- | ---: | ---: | ---: |
| **Stacking** | **80.33** | **79.61** | **53.61** |
| Tuned histogram gradient boosting | 88.00 | 124.25 | 88.60 |
| Equal-weight voting | 91.44 | 127.04 | 89.18 |
| Bagged decision trees | 99.60 | 122.48 | 84.93 |
| Linear regression with a workday morning indicator | 113.06 | 150.90 | 105.56 |
| Ordinary least squares | 119.24 | 158.01 | 110.08 |
| Training-set mean | 180.67 | 232.14 | 174.72 |

Stacking reduced test RMSE by **65.7%** compared with predicting the training-set mean every hour. Its test R² was **0.869**. A block bootstrap using 2,000 draws of 24-hour blocks estimated a 95% confidence interval of **75.95 to 83.36** for test RMSE.

### How stacking worked

Histogram gradient boosting and XGBoost each predicted demand for later hours using only earlier training observations. We then trained a linear regression on those out-of-fold predictions to learn how to combine them. For the final evaluation, we refit both tree models on the full training period and applied the learned combination to their test predictions.

## Data and evaluation

The [UCI Bike Sharing Dataset](https://archive.ics.uci.edu/dataset/275/bike+sharing+dataset) contains **17,379 hourly observations** and 17 original columns. Each row records system-wide rentals for one observed hour in 2011 or 2012.

| Period | Dates | Hours | Purpose |
| --- | --- | ---: | --- |
| Training | Jan 1, 2011 – Aug 7, 2012 | 13,915 | Feature selection, tuning and five expanding-window validation folds |
| Test | Aug 8 – Dec 31, 2012 | 3,464 | Evaluate performance on later dates |

- **Target** — `cnt` is the total number of rentals during the hour. We excluded `casual` and `registered` because they add up to `cnt` and would reveal the answer.
- **Predictors** — The models used 11 calendar and weather variables. We tested whether a workday morning indicator and a squared temperature term improved linear regression.
- **Model comparison** — We evaluated linear and regularized regression, nearest neighbors, support vector regression, decision trees, bagging, random forests, boosting, voting and stacking. Each validation fold trained on earlier hours and evaluated on the next block of hours.

**Limits of the results.** The evaluation used observed weather. A live forecast would need weather predictions available at the time of planning. The test period covers only August through December 2012, so performance across a full year or a modern bike network remains uncertain.

## Run the analysis

1. Open the linked notebook in Google Colab or Jupyter. To run locally, install the dependencies in a Python environment and start JupyterLab.

   ```bash
   python -m pip install jupyterlab pandas numpy scipy matplotlib seaborn scikit-learn xgboost scikit-optimize
   jupyter lab
   ```

2. Run the cells in order. The notebook downloads the UCI archive and reads `hour.csv` automatically. To use the included CSV instead, place it beside the notebook and replace the UCI download cell with the following code.

   ```python
   df = pd.read_csv("hour(1).csv")
   display(df.head())
   ```

3. Stop after Section 10. The last two code cells mount Google Drive and export a PDF using a team-specific path. They are optional and can be skipped when running the analysis.

To review the saved results without retraining, start at **Section 5** for the model comparison, confidence interval, feature importance and hourly errors.

## Team

| Contributor | Primary contributions |
| --- | --- |
| Ateh Nji-Tanji | Baselines, preprocessing, feature selection, linear models, model comparison and error analysis |
| Muntira (View) Samalapa | Business problem, exploratory analysis, decision trees, bagging, random forests and recommendations |
| Malak Taoujni | Data sourcing, exploratory analysis, boosting, stacking and hyperparameter optimization |
| Yimei (Emily) Zhao | Data cleaning, time-series validation, KNN, support vector regression, test evaluation and uncertainty analysis |
