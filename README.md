# 🚢 Titanic Survival Prediction System

## Pluto Academy AI & Machine Learning Internship – Project 02

### 📌 Project Overview

This project builds and evaluates multiple Machine Learning models to predict whether a passenger survived the Titanic disaster based on demographic and travel-related features.

---

## 🎯 Objectives

* Preprocess real-world data
* Engineer relevant features
* Train multiple ML models
* Compare model performance
* Select the best predictive model

---

## 🛠️ Technologies Used

* Python
* Pandas
* NumPy
* Scikit-Learn
* Matplotlib
* Seaborn
* Google Colab

---

## 📂 Dataset

Dataset: Titanic Survival Prediction

Source:
https://www.kaggle.com/c/titanic

---

## 🔍 Project Workflow

### 1. Data Preprocessing

* Missing value handling
* Feature selection
* Data cleaning

### 2. Feature Engineering

* Label Encoding
* Correlation Analysis
* Feature Importance Analysis

### 3. Model Training

Three machine learning models were trained:

* Logistic Regression
* Random Forest Classifier
* K-Nearest Neighbors (KNN)

### 4. Model Evaluation

Metrics used:

* Accuracy
* Precision
* Recall
* F1 Score

---

## 📊 Model Comparison

| Model               | Accuracy |
| ------------------- | -------: |
| Logistic Regression |   81.01% |
| Random Forest       |   82.12% |
| KNN                 |   70.39% |

---

## 🏆 Best Model

### Random Forest Classifier

Performance:

* Accuracy: 82.12%
* Precision: 80.88%
* Recall: 74.32%
* F1 Score: 77.46%

Random Forest achieved the best overall performance and was selected as the final model.

---

## 📈 Feature Importance

Top contributing features:

1. Sex
2. Fare
3. Age
4. Passenger Class (Pclass)

These factors had the greatest influence on survival prediction.

---

## 📊 Confusion Matrix Summary

* Correctly classified non-survivors: 92
* Correctly classified survivors: 55
* False positives: 13
* False negatives: 19

---

## 📸 Project Screenshots

### Model Comparison

![Model Comparison](screenshots/model_comparision.png)

### Confusion Matrix

![Confusion Matrix](screenshots/confusion_matrix.png)

### Feature Importance

![Feature Importance](screenshots/feature_importance.png)

---

## 📌 Conclusion

Random Forest outperformed Logistic Regression and KNN, making it the most effective model for Titanic survival prediction. Feature analysis revealed that gender, fare, and age were the strongest predictors of survival.

---

## 👨‍💻 Author

**Harshit**

AIML Engineering Student
JSS Academy of Technical Education

---

## ⭐ Internship Project

Submitted as part of the Pluto Academy AI & Machine Learning Internship Program.
