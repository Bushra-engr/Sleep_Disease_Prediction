# 💤 Sleep Health & Lifestyle Prediction

End-to-End Machine Learning Project

# 📌 Project Overview

This project explores how lifestyle and health factors such as sleep duration, physical activity, stress level, and BMI influence a person’s sleep health.
The objective is to build a multi-class Machine Learning model that predicts whether a person is:

Healthy

Suffering from Sleep Apnea

Suffering from Insomnia

The project follows the complete Data Science workflow, covering:

Exploratory Data Analysis (EDA)

Data preprocessing & outlier handling

Model building with pipelines

Hyperparameter tuning using cross-validation

Model evaluation and error analysis

# 📂 Dataset Description

Total Rows: 374

Total Columns: 13

# 🔢 Numerical Features

Age

Sleep Duration

Quality of Sleep

Physical Activity Level

Stress Level

Heart Rate

Daily Steps

# 🔠 Categorical Features

Gender

Occupation

BMI Category

Blood Pressure

# 🎯 Target Variable

Sleep Disorder (Multi-class):

0 → Healthy

1 → Sleep Apnea

2 → Insomnia

# 🛠️ Tech Stack

Language: Python

Data Handling: Pandas, NumPy

Visualization: Matplotlib, Seaborn

Machine Learning:

Scikit-Learn

Random Forest Classifier

Pipelines & ColumnTransformer

GridSearchCV

Stratified K-Fold Cross-Validation

# ⚙️ Key Steps Performed
## 1️⃣ Data Cleaning & Preprocessing

Handled missing values in the target column by treating them as “Healthy”.

Encoded the target variable into numerical classes (0, 1, 2).

Dropped Person ID to prevent data leakage and overfitting.

Built a unified preprocessing pipeline for:

Numerical imputation + scaling

One-Hot Encoding of categorical features

## 2️⃣ Exploratory Data Analysis (EDA)

Used histograms and KDE plots to understand feature distributions.

Used boxplots to analyze relationships between Sleep Disorder and:

Age

BMI Category

Blood Pressure

Key Observations:

Higher stress levels and BMI are associated with sleep disorders.

Older individuals show a higher tendency toward Sleep Apnea.

Sleep duration and sleep quality are strongly correlated.

## 3️⃣ Outlier Handling (IQR Method)

Implemented a custom IQR-based function to detect and cap outliers.

The dataset was largely clean, with minor outliers observed in Heart Rate.

## 4️⃣ Model Building & Validation

Algorithm: Random Forest Classifier
(chosen for robustness and stability on small datasets)

Validation Strategy:

Stratified K-Fold Cross-Validation to preserve class distribution.

GridSearchCV applied only on training folds to avoid data leakage.

Pipeline Includes:

Preprocessing

Model training

Hyperparameter tuning

# 📊 Model Performance
Metric	Score
Best Cross-Validation Accuracy	90.96%
Final Test Accuracy	82.67%
Macro F1-Score	0.80
# 🔍 Confusion Matrix Insights

Healthy class: Predicted very accurately.

Insomnia: High precision and stable predictions.

Sleep Apnea: Lower recall (~56%) due to fewer samples.

# ⚠️ Error Analysis (Critical Insight)

Total misclassified samples: 13

Type-II Errors (False Negatives):

8 cases where the model predicted Healthy while the patient actually had Sleep Apnea or Insomnia.

# 📌 Reason:
Class imbalance and limited Sleep Apnea samples reduce recall for this class.

This analysis highlights why accuracy alone is not sufficient in healthcare-related problems.

# 🚀 Future Improvements

Data Expansion: Collect more Sleep Apnea samples to improve recall.

Advanced Feature Engineering:

BMI / Sleep Duration ratio

Stress × Sleep Duration interaction features

Imbalance Handling:

Class-weighted loss

SMOTE-based resampling

Deployment:

Deploy the trained pipeline using Streamlit for real-time predictions.

# 🧠 Key Learning Outcomes

Importance of cross-validation on small datasets

Handling multi-class imbalance

Building leakage-free ML pipelines

Performing error analysis beyond accuracy

Translating ML results into health-driven insights

# 👤 Author

[Bushra Khan]
Aspiring Data Scientist / ML Engineer
Focused on building explainable, production-ready ML systems
