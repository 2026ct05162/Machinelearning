# Problem statement

This project compares five classification methods for assigning each observation to one of three classes: GALAXY, STAR, or QSO. Using the same stratified 80:20 train-test split for every model and comparing the test-set results with accuracy, AUC, precision, recall, F1, and Matthews correlation coefficient (MCC).

# Dataset description

| Description | Value |
|---|---|
| Dataset | Stellar Classification Dataset - SDSS17 |
| Observations | 100,000 |
| Source | Sloan Digital Sky Survey (SDSS) |
| Feature columns | 17 |
| Class column | GALAXY, STAR, QSO |
| Identifier fields removed | 6 |
| Features remaining | 11 numeric features |
| Missing values | None  - no strategy was needed to handle missing values as there were none|
| Duplicate rows | None |
| Train-test split | Stratified 80:20 |
| Random state | 42 |
| Categorical features |  No categorical features exist |
| Feature scaling - fit on train only | StandardScaler is fit on the training split only |
| Dropped identifier columns | obj_ID, run_ID, rerun_ID, cam_col, field_ID, and fiber_ID |

The dataset  contains 100,000 observations of space taken by the Sloan Digital Sky Survey (SDSS). Each observation is noted  by 17 feature columns and a class column that  identifies it to be either a star (21594),or galaxy (59445) nor quasar (18961), there are no missing values or duplicate rows, 11 features remain post removal of 6 identifier fields.

I used this dataset because it has three labeled classes and enough observations to compare the five classifiers on the same data. The notebook checks for missing values and exact duplicate rows; neither was found. It removes six identifier fields before training, leaving 11 numeric features. The class counts are GALAXY: 59,445 (59.45%), STAR: 21,594 (21.59%), and QSO: 18,961 (18.96%). The notebook uses a stratified 80:20 train-test split with random state 42.

Dataset source: Stellar Classification Dataset - SDSS17 on Kaggle  
https://www.kaggle.com/datasets/fedesoriano/stellar-classification-dataset-sdss17

# Github Repository Link

https://github.com/2026ct05162/Machinelearning.git

```text
Machinelearning/
├── models/
│   ├── decision_tree.pkl
│   ├── gaussian_naive_bayes.pkl
│   ├── k_nearest_neighbors.pkl
│   ├── logistic_regression.pkl
│   ├── multiclassification.ipynb
│   └── random_forest.pkl
├── .gitignore
├── README.md
├── confusion-matrices.png
├── image-1.png
├── image-2.png
├── image-3.png
├── image.png
├── requirements.txt
├── star_classification.csv
├── star_classification_models.pkl
├── test_data.csv
└── test_scaled.csv
```

# Models used:

## Running the notebook

Install the listed packages along with Jupyter, then open the notebook from the models folder its relative path to star_classification.csv works:

```bash
python -m pip install -r requirements.txt jupyter
cd models
jupyter notebook multiclassification.ipynb
```

The notebook saves one .pkl file for each fitted model. Each saved artifact includes the fitted scaler, feature order, and class mapping as well as the classifier.

The assignment lists five classifiers by name, although one line refers to “6 models.” This comparison includes the five named models. Precision, recall, and F1 are macro-averaged; AUC uses one-vs-rest with macro averaging. MCC is calculated across the three classes.

## Comparison Table:

| ML Model Name | Accuracy | AUC | Precision | Recall | F1 | MCC |
|---|---:|---:|---:|---:|---:|---:|
| Logistic Regression | 0.9574 | 0.9884 | 0.9548 | 0.9487 | 0.9510 | 0.9246 |
| Decision Tree | 0.9698 | 0.9738 | 0.9644 | 0.9660 | 0.9652 | 0.9464 |
| kNN | 0.9457 | 0.9752 | 0.9476 | 0.9312 | 0.9389 | 0.9031 |
| Gaussian Naive Bayes | 0.7124 | 0.9280 | 0.7760 | 0.6314 | 0.5922 | 0.4839 |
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
| Overall winner for this dataset | Random Forest is the overall winner on this holdout split. It is seen as the best macro F1 and the highest value for every metric in the comparison table, as results describe this single split; cross-validation would be needed to check and validate the same against different samples. |
