

#  Rock vs Mine Prediction using Machine Learning

## Project Overview

This project builds a machine learning model to classify sonar signals as either **Rock (R)** or **Mine (M)**.

The dataset consists of sonar signal returns at different frequency bands, where each feature represents the energy of the signal within a specific frequency range.

---

##  Dataset overview

* 60 numerical features (frequency band energies)
* 1 target label:

  * `R` → Rock
  * `M` → Mine

---

##  Workflow

* Data preprocessing and cleaning
* Exploratory Data Analysis (EDA)
* Feature scaling using StandardScaler
* Model training:

  * Logistic Regression
  * Decision Tree classifier
  * Random Forest classifier
* Evaluation using:

  * Accuracy
  * Recall (priority metric)
  
* Cross-validation for robust evaluation

---

## Key Insight

Recall was prioritized to minimize false negatives, as misclassifying a mine as a rock can be critical.

---

##  Model Deployment

The trained model and scaler are saved using `pickle` and can be used for future predictions.

---

##  Technologies Used

* Python
* scikit-learn
* pandas
* matplotlib / seaborn

---

## Future Improvements

* Hyperparameter tuning
* ROC-AUC analysis
* Exploring with SVC

---
