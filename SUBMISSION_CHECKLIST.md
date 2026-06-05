# Submission Checklist

## Assignment Requirements

- [x] EDA notebook with missing values, outliers, imbalance, distributions, bivariate analysis and business insights
- [x] Preprocessing notebook with label encoding, one-hot encoding, StandardScaler, MinMaxScaler, derived features, feature selection and imbalance handling
- [x] Classification notebook with all five required tuned algorithms
- [x] Classification metrics, confusion matrices, ROC analysis, comparison and selected model
- [x] Regression notebook with all seven required tuned algorithms
- [x] Regression metrics, actual-versus-predicted plots, residuals, coefficients and selected model
- [x] SHAP global and local explanations
- [x] Partial Dependence Plots for the top three features
- [x] Evidence-backed business recommendations
- [x] Top-100 intervention list and ROI comparison

## Repository Requirements

- [x] Complete README with setup, execution, results, architecture and tech stack
- [x] Pinned `requirements.txt`
- [x] Raw and processed data directory structure with data dictionary
- [x] Reusable `src` modules with docstrings
- [x] Saved classifier, regressor, scaler and encoder
- [x] Classification and regression reports
- [x] Exported report figures
- [x] Unit tests
- [x] GitHub Actions CI workflow
- [x] Dockerfile
- [x] More than 10 meaningful local commits
- [x] Feature branches for major tasks
- [x] Pull request template

## Verified Locally

- [x] All five notebooks execute from top to bottom
- [x] All notebook code cells have execution counts
- [x] No notebook contains stored error output
- [x] `python -m pytest` passes
- [x] Raw and processed CSV files are ignored by Git
- [x] Git working tree is clean

## External Publishing Step

Create the empty public repository `SaiAdarshAbbineni/teleconnect-ml`, add it as `origin`, push `main` and all feature branches, then use GitHub pull requests for future changes.

```bash
git remote add origin https://github.com/SaiAdarshAbbineni/teleconnect-ml.git
git push -u origin main
git push origin --all
```
