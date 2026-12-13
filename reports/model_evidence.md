# Model Evidence

All numbers come from the saved notebook outputs and the CSV files in `results/`. The file behind each table is named beside it.

## 1. Temporal split

| Split | Months (2025) | Rows | Rows with known churn label | Use |
|---|---|---|---|---|
| Train | January to August | 379,105 | 372,602 | Fit preprocessing and models |
| Validation | September to October | 106,721 | 104,830 | Compare and select models |
| Final test | November to December | 106,974 | 105,144 | One final evaluation |

No month appears in more than one split (checked in Phase 11 of the notebook).

## 2. Leakage control

- Excluded from features: `customer_id`, `ingest_batch_id`, `snapshot_month`, `churn_next_30d`, `next_month_data_gb`.
- 15 snapshot-time features are used: 11 numeric and 4 categorical, giving 28 columns after one-hot encoding.
- The preprocessing pipeline (median imputation and scaling for numeric fields, most-frequent imputation and one-hot encoding for categorical fields) is fitted on the training months only and then applied to validation and test.
- Records with an unknown churn label are excluded from training and from every metric.
- The final model was chosen on validation. The test months were scored once.

## 3. Churn classification: validation comparison

Threshold 0.5, September to October. Source: `results/all_model_comparison.csv`.

| Model | Accuracy | Precision | Recall | F1 | ROC-AUC | PR-AUC |
|---|---|---|---|---|---|---|
| Logistic Regression (linear baseline) | 0.7011 | 0.3142 | 0.6470 | 0.4230 | 0.7411 | 0.3908 |
| Random Forest (ensemble) | 0.7202 | 0.3268 | 0.6157 | 0.4269 | 0.7414 | 0.4033 |
| Keras MLP (64-32-1) | 0.7122 | 0.3214 | 0.6300 | 0.4257 | 0.7419 | 0.4050 |

At the 8% review capacity (8,386 of 104,830 validation customers). Source: notebook Phase 16.

| Model | Churners in top 8% | Precision at 8% | Recall at 8% |
|---|---|---|---|
| Logistic Regression | 4,249 | 50.67% | 23.94% |
| Random Forest | 4,341 | 51.76% | 24.46% |
| Keras MLP | 4,295 | 51.22% | 24.20% |

Random Forest was selected because it finds the most churners inside the 8% capacity. The margin over the other two is small: all three have an ROC-AUC of about 0.74.

`results/phase16_model_comparison.csv` holds only the Logistic Regression and Random Forest rows. The MLP row above is taken from the notebook's printed output.

## 4. MLP details

- Architecture: Dense 64 (ReLU), Dense 32 (ReLU), Dense 1 (sigmoid), on the same 28 preprocessed features.
- Adam optimiser, binary cross-entropy, batch size 512, up to 30 epochs.
- Class weights 0.60 for non-churn and 2.97 for churn.
- Early stopping on validation loss with patience 4, restoring the best weights.
- No CNN or RNN layers are used.
- Learning curves: `figures/18_…`, `19_…` and `20_…`. Confusion matrix: `figures/22_keras_mlp_confusion_matrix.png`.

The MLP performs on a par with the classical models. It does not beat them on this tabular data.

## 5. Final test: Random Forest, November to December

At the 8% queue. Source: `results/final_test_metrics.csv`.

| Metric | Value |
|---|---|
| Customers scored | 106,974 |
| Queue size | 8,557 |
| Queue members with known outcome | 8,408 |
| Churners in the queue | 4,262 |
| Precision at 8% | 50.69% |
| Recall at 8% | 23.68% (of 18,002) |

At threshold 0.5, on the 105,144 test customers with a known outcome. These figures were recomputed from `results/final_test_predictions.csv` while packaging the submission. The notebook itself reports only the 8% queue metrics for the test months.

| Accuracy | Precision | Recall | F1 | ROC-AUC | PR-AUC |
|---|---|---|---|---|---|
| 0.7191 | 0.3277 | 0.6096 | 0.4263 | 0.7398 | 0.4023 |

Confusion counts: 10,974 true positives, 22,510 false positives, 7,028 false negatives, 64,632 true negatives.

Test performance is close to validation (ROC-AUC 0.7398 against 0.7414), so the model holds up on later months.

## 6. Regression: next-month data usage

Source: `results/usage_regression_validation_comparison.csv` and `results/usage_regression_test_comparison.csv`.

| Split | Model | MAE (GB) | RMSE (GB) | R² |
|---|---|---|---|---|
| Validation | Median baseline | 21.62 | 39.01 | -0.137 |
| Validation | Random Forest Regressor | 4.29 | 8.02 | 0.952 |
| Test | Median baseline | 21.73 | 39.36 | -0.137 |
| Test | Random Forest Regressor | 4.30 | 8.06 | 0.952 |

`next_month_data_gb` is used only as the target and never as a feature. The baseline is the training median (14.07 GB). A linear regression baseline was not fitted. Per-customer test predictions are in `results/next_month_usage_predictions.csv`.

## 7. Failure examples

Full lists: `results/false_positives.csv` (22,510 rows) and `results/false_negatives.csv` (7,028 rows).

False positives, scored at or above 0.5 but did not churn:

| customer_id | Plan | Region | Contract | Churn score |
|---|---|---|---|---|
| TEL00330998 | Standard | North | Month-to-month | 0.906 |
| TEL00330799 | Unlimited | North | Prepaid | 0.770 |
| TEL00331006 | Standard | North | Prepaid | 0.725 |
| TEL00330800 | Premium | West | Annual | 0.683 |

False negatives, churned but scored below 0.5:

| customer_id | Plan | Region | Contract | Churn score |
|---|---|---|---|---|
| TEL00331512 | Basic | South | Annual | 0.492 |
| TEL00331154 | Standard | West | Month-to-month | 0.489 |
| TEL00330748 | Standard | South | Annual | 0.369 |
| TEL00330645 | Standard | South | Month-to-month | 0.325 |

Several false negatives sit just under the threshold, so the cut-off matters for these customers.

Error rate by group (false positives plus false negatives, divided by customers with a known outcome):

| Contract type | Customers | False positives | False negatives | Error rate |
|---|---|---|---|---|
| Month-to-month | 40,918 | 11,656 | 2,632 | 34.92% |
| Prepaid | 24,228 | 5,628 | 1,592 | 29.80% |
| Annual | 31,536 | 4,327 | 2,208 | 20.72% |
| Two-year | 8,462 | 899 | 596 | 17.67% |

By plan the error rate ranges from 26.63% (Unlimited) to 28.48% (Premium), and by region from 26.31% (West) to 30.04% (East). Source: `results/errors_by_contract.csv`, `errors_by_plan.csv`, `errors_by_region.csv`.

The model over-predicts churn for month-to-month customers. That group has the highest true churn rate, and the balanced class weights push more of its borderline customers above 0.5.
