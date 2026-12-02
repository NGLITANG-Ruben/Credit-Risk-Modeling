## Model comparison (test set, 1200 borrowers)

| Metric | Logistic Regression | XGBoost |
|---|---|---|
| AUC | 0.8808 | 0.8700 |
| Gini | 0.7615 | 0.7400 |
| KS | 0.6000 | 0.5953 |
| Recall (default) | 0.7485 | 0.7066 |
| Precision (default) | 0.4401 | 0.4591 |

5-fold CV AUC (train): Logistic Regression 0.904 (+/- 0.008), XGBoost 0.892 (+/- 0.013)

Best model by AUC: **Logistic Regression**

## Scorecard risk grades (default rate in %)

| Grade | n_borrowers | default_rate | avg_score |
|---|---|---|---|
| E | 240 | 49.1700 | 473.7000 |
| D | 240 | 11.2500 | 550.3000 |
| C | 240 | 5.0000 | 577.5000 |
| B | 240 | 3.3300 | 603.6000 |
| A | 240 | 0.8300 | 641.3000 |

Default rate decreases from E to A: True

## Expected Loss and capital (test set)

- Total exposure (EAD): 1,295,395,000
- Predicted Expected Loss: 106,348,603 (8.21% of EAD)
- Actual observed loss: 111,432,150
- Predicted / actual ratio: 0.95
- Unexpected loss capital: 67,628,531 (5.22% of EAD)
