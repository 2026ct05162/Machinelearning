 0.7124 | 0.9280 | 0.7760 | 0.6314 | 0.5922 | 0.4839 |
| Random Forest | 0.9806 | 0.9957 | 0.9803 | 0.9748 | 0.9774 | 0.9655 |

![alt text](confusion-matrices.png)

## Model configuration

| Model | Configuration |
|---|---|
| Logistic Regression | lbfgs solver; maximum 1,000 iterations. |
| Decision Tree | Entropy criterion; random state 42. |
| kNN | 5 neighbors; all available CPU cores. |
| Naive Bayes | Gaussian Naive Bayes. |
| Random Forest (Ensemble) | 200 trees; entropy criterion; random state 42. |

![alt text](image-2.png)
![alt text](image-3.png)

## Observation about model performance

| Model | Observation |
|---|---|
| Logistic Regression | It scores 95.74% accuracy and 0.9510 macro F1. It performs consistently, but its QSO recall is lower than its recall for GALAXY and STAR (0.88). |
| Decision Tree | It reaches 96.98% accuracy and 0.9652 macro F1. Its class report is strong for STAR and GALAXY, while QSO remains the least-recalled class (0.93). |
| kNN | It scores 94.57% accuracy and 0.9389 macro F1. QSO precision is high (0.97), but QSO recall is 0.90, so some QSOs are missed. |
| Naive Bayes | It has the lowest accuracy (71.24%) and macro F1 (0.5922). STAR recall is only 0.15, which makes its overall class balance weak on this dataset. |
| Random Forest (Ensemble) | It leads on all six reported metrics: 98.06% accuracy, 0.9957 AUC, 0.9774 macro F1, and 0.9655 MCC. It also has the strongest QSO recall among these models (0.94). |

## Overall winner for this dataset

Random Forest is the overall winner on this holdout split. It is seen as the best macro F1 and the highest value for every metric in the comparison table, as results describe this single split; cross-validation would be needed to check and validate the same against different samples.
