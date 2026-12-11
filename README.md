# Industry Project 01 | Manufacturing Defect Prediction

A practical rare-event classification case using synthetic data. The design targets 0.5% minority events, 150 predictors and up to 10 million observations.

## Method

- Python and SAS OnDemand bootstrap from 20 synthetic observations; separate Monte Carlo simulation with correlated and nonlinear predictors.
- Batch processing, DuckDB SQL, MongoDB document analytics and exploratory analysis.
- Compare baseline logistic regression and training-only SMOTE using an untouched test set; report precision, recall, F1 and average precision.
- Streamlit live queries and Power BI reporting; local AI for reviewed summaries.

## Case details and results

[Case study](cases/manufacturing/README.md). Verified metrics and dashboard screenshots will be added after execution. Simulated rates are assumptions, not industry benchmarks. This is not a validated production model.

Related project: [fraud-detection](https://github.com/limfw/fraud-detection). Both projects share a methodology but train separate models.
