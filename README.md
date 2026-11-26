a. Problem statement - This project compares five classification methods for assigning each observation to one of three classes: GALAXY, STAR, or QSO. Using the same stratified 80:20 train-test split for every model and comparing the test-set results with accuracy, AUC, precision, recall, F1, and Matthews correlation coefficient (MCC).
b. Dataset description - 
c. Github Repository Link [2 marks for maintaining the github repo with all required files]
d. Models used: 
Running the notebook
Install the listed packages along with Jupyter, then open the notebook from the models folder so its relative path to star_classification.csv works:
python -m pip install -r requirements.txt jupyter
cd models
jupyter notebook multiclassification.ipynb
The notebook saves one .pkl file for each fitted model. Each saved artifact includes the fitted scaler, feature order, and class mapping as well as the classifier.
The assignment lists five classifiers by name, although one line refers to “6 models.” This comparison includes the five named models. Precision, recall, and F1 are macro-averaged; AUC uses one-vs-rest with macro averaging. MCC is calculated across the three classes.

Make a Comparison Table with the evaluation metrics calculated for all the 6  models as below: 
Comparison table
ML Model Name	Accuracy	AUC	Precision	Recall	F1	MCC
Logistic Regression	0.9574	0.9884	0.9548	0.9487	0.9510	0.9246
Decision Tree	0.9698	0.9738	0.9644	0.9660	0.9652	0.9464
kNN	0.9457	0.9752	0.9476	0.9312	0.9389	0.9031
Gaussian Naive Bayes	0.7124	0.9280	0.7760	0.6314	0.5922	0.4839
Random Forest	0.9806	0.9957	0.9803	0.9748	0.9774	0.9655

ML Model Name
Model	Configuration
Logistic Regression	lbfgs solver; maximum 1,000 iterations.
Decision Tree	Entropy criterion; random state 42.
kNN	5 neighbors; all available CPU cores.
Naive Bayes	Gaussian Naive Bayes.
Random Forest (Ensemble)	200 trees; entropy criterion; random state 42.
![alt text](image-2.png)
![alt text](image-3.png)
ML Model Name	Observation about model performance
Logistic Regression	It scores 95.74% accuracy and 0.9510 macro F1. It performs consistently, but its QSO recall is lower than its recall for GALAXY and STAR (0.88).
Decision Tree	It reaches 96.98% accuracy and 0.9652 macro F1. Its class report is strong for STAR and GALAXY, while QSO remains the least-recalled class (0.93).
kNN	It scores 94.57% accuracy and 0.9389 macro F1. QSO precision is high (0.97), but QSO recall is 0.90, so some QSOs are missed.
Naive Bayes	It has the lowest accuracy (71.24%) and macro F1 (0.5922). STAR recall is only 0.15, which makes its overall class balance weak on this dataset.
Random Forest (Ensemble)	It leads on all six reported metrics: 98.06% accuracy, 0.9957 AUC, 0.9774 macro F1, and 0.9655 MCC. It also has the strongest QSO recall among these models (0.94).

Random Forest is the overall winner on this holdout split. It is seen as the best macro F1 and the highest value for every metric in the comparison table, as results describe this single split; cross-validation would be needed to check and validate the same against different samples.