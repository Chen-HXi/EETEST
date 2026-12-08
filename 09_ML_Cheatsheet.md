# 09 — Machine Learning Cheatsheet

## Task types

| Task | Output | Example |
|---|---|---|
| Regression | Continuous value | Predict power or temperature |
| Classification | Discrete class | Stable/unstable, fault type |
| Clustering | Groups without labels | Discover operating regimes |
| Forecasting | Future value/sequence | Load or signal forecasting |
| Anomaly detection | Anomaly score/label | Abnormal sensor detection |
| Signal reconstruction | Reconstructed signal | Denoising or missing-signal recovery |

## Common algorithms

| Algorithm | Typical use | Caution |
|---|---|---|
| Linear/Logistic Regression | Simple baseline | Limited nonlinear representation |
| Decision Tree | Interpretable nonlinear model | Can overfit |
| Random Forest | Tabular nonlinear data | Extrapolation may be weak |
| Gradient Boosting | Strong tabular baseline | Tune only on validation data |
| SVM | Moderate-sized classification/regression | Scaling and hyperparameters matter |
| MLP | General nonlinear mapping | Needs suitable scaling/regularization |
| CNN | Local patterns in signals/images | Input structure must justify convolution |
| RNN/LSTM/GRU | Sequential dependencies | Respect temporal order in splitting |
| Transformer | Long-range sequence relations | Can require substantial data/compute |
| K-means | Unsupervised grouping | Choose cluster count; scale features |

## Regression metrics
- **MAE**: average absolute error; same unit as target.
- **MSE**: average squared error; penalizes large errors.
- **RMSE**: square root of MSE; same unit as target.
- **R²**: variance-explanation score; may be negative on test data.

Usually lower MAE/RMSE and higher R² are preferred, but compare on the same test set and target scale.

## Classification metrics
- **Accuracy**: fraction correct; can mislead with imbalanced classes.
- **Precision**: among predicted positives, fraction truly positive.
- **Recall**: among actual positives, fraction detected.
- **F1**: harmonic mean of precision and recall.
- **Confusion matrix**: class-wise error counts.
- **ROC-AUC / PR-AUC**: ranking metrics; PR-AUC is often useful for rare positives.

## Validation principles
1. Split before fitting preprocessing.
2. Fit scalers/imputers/feature selectors on training data only.
3. Use validation data for model selection.
4. Use test data for final evaluation, not tuning.
5. For time series, respect chronological order.
6. For repeated measurements from the same subject/device/site, consider group splits.
7. Check class balance and report suitable metrics.
8. Compare models under equivalent splits and conditions.
9. Report variability across seeds/folds when feasible.
10. Predictive association does not establish causality.

## Common pitfalls
- **Overfitting**: training performance much better than validation/test.
- **Underfitting**: poor performance across all splits.
- **Data leakage**: test/future/target information enters training.
- **Distribution shift**: test conditions differ from training.
- **Class imbalance**: majority class dominates accuracy.
- **Scale mismatch**: metrics or physics loss use inconsistent scales.
- **Unfair comparison**: different splits, preprocessing, or tuning budgets.
- **Reproducibility gaps**: unrecorded seed, data version, or environment.

Start with the simplest reasonable baseline. Add complexity only to test a clear hypothesis.
