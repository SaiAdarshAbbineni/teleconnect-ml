# TeleConnect Customer Churn Prediction and Revenue Forecasting

This project builds a complete supervised-learning pipeline for TeleConnect. It predicts customer churn, forecasts monthly revenue per customer, explains model decisions and converts the results into targeted business recommendations.

## Dataset

The project uses the [IBM Telco Customer Churn dataset on Kaggle](https://www.kaggle.com/datasets/blastchar/telco-customer-churn). It contains 7,043 customer records covering services, contracts, billing, tenure and churn status.

The original CSV is not committed to Git. Download it and place it at:

```text
data/raw/WA_Fn-UseC_-Telco-Customer-Churn.csv
```

See [data/README.md](data/README.md) for the data dictionary and engineered-feature definitions.

## Results Summary

### Churn Classification

The tuned RBF SVM was selected as the final classifier.

| Metric | Result |
|---|---:|
| Accuracy | 0.78 |
| Precision | 0.57 |
| Recall | 0.70 |
| F1-score | 0.63 |
| ROC-AUC | 0.81 |

The most important churn-risk groups were short-tenure customers, month-to-month contracts, fiber-optic users and electronic-check users.

### Revenue Regression

The tuned RBF SVR was selected as the final regressor.

| Metric | Result |
|---|---:|
| MAE | 0.0244 |
| RMSE | 0.0314 |
| R-squared | 0.9990 |
| Adjusted R-squared | 0.9990 |

Regression metrics use the standardized `MonthlyCharges` target produced by the preprocessing notebook. Target-derived features were removed to prevent leakage.

### Business Impact

Targeting the top 100 model-ranked customers reached 59 churners in the held-out sample, compared with approximately 27 expected through random targeting. Under the assignment assumptions, estimated ROI improved from 1.65 to 4.90.

## Installation

```bash
git clone https://github.com/your-username/teleconnect-ml-assignment.git
cd teleconnect-ml-assignment

python -m venv venv
```

Activate the environment:

```bash
# Windows
venv\Scripts\activate

# macOS or Linux
source venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

## How to Run

1. Download the dataset and place it in `data/raw/`.
2. Run the notebooks in order:

```bash
jupyter nbconvert --to notebook --execute --inplace notebooks/01_EDA.ipynb
jupyter nbconvert --to notebook --execute --inplace notebooks/02_preprocessing.ipynb
jupyter nbconvert --to notebook --execute --inplace notebooks/03_classification.ipynb
jupyter nbconvert --to notebook --execute --inplace notebooks/04_regression.ipynb
jupyter nbconvert --to notebook --execute --inplace notebooks/05_interpretation.ipynb
```

3. Regenerate saved classification and preprocessing artifacts:

```bash
python -m src.train_artifacts
```

4. Regenerate exported report figures:

```bash
python -m src.generate_figures
```

5. Run automated tests:

```bash
pytest
```

## Notebooks

| Notebook | Purpose |
|---|---|
| `01_EDA.ipynb` | Missing values, outliers, imbalance, distributions and business insights |
| `02_preprocessing.ipynb` | Encoding, scaling, feature engineering, selection and imbalance handling |
| `03_classification.ipynb` | Five tuned churn classifiers and final model comparison |
| `04_regression.ipynb` | Seven tuned revenue regressors, residuals and coefficient analysis |
| `05_interpretation.ipynb` | SHAP, PDP, customer targeting, recommendations and ROI |

## Project Architecture

```text
teleconnect-ml/
|-- README.md
|-- requirements.txt
|-- Dockerfile
|-- .github/workflows/ci.yml
|-- data/
|   |-- raw/
|   |-- processed/
|   |-- README.md
|-- notebooks/
|   |-- 01_EDA.ipynb
|   |-- 02_preprocessing.ipynb
|   |-- 03_classification.ipynb
|   |-- 04_regression.ipynb
|   |-- 05_interpretation.ipynb
|-- src/
|   |-- data_loader.py
|   |-- preprocessing.py
|   |-- classifiers.py
|   |-- regressors.py
|   |-- evaluation.py
|   |-- train_artifacts.py
|   |-- generate_figures.py
|   |-- utils.py
|-- models/
|   |-- best_classifier.pkl
|   |-- best_regressor.pkl
|   |-- scaler.pkl
|   |-- encoder.pkl
|-- reports/
|   |-- figures/
|   |-- classification_report.md
|   |-- regression_report.md
|   |-- top_100_retention_targets.csv
|-- tests/
|   |-- test_preprocessing.py
|   |-- test_evaluation.py
|   |-- test_models.py
```

## Tech Stack

- **pandas and NumPy:** data cleaning, feature engineering and analysis
- **scikit-learn:** supervised models, preprocessing, tuning and evaluation
- **imbalanced-learn:** SMOTE and random undersampling
- **Matplotlib and Seaborn:** visual analysis and model plots
- **SHAP:** global and local model explanations
- **pytest:** automated unit tests
- **GitHub Actions:** continuous integration
- **Docker:** reproducible notebook environment

## Detailed Reports

- [Classification report](reports/classification_report.md)
- [Regression report](reports/regression_report.md)
- [Top 100 retention targets](reports/top_100_retention_targets.csv)

## Reproducibility Notes

- `random_state=42` is used throughout model training and data splitting.
- Regression target-derived features are excluded to prevent leakage.
- SMOTE is applied only to training data.
- All five notebooks are designed to execute from top to bottom.
