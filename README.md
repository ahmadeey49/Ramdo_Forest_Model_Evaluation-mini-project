# Random Forest Classification – Airline Customer Satisfaction Analysis

## Project Overview

This project applies Machine Learning techniques to predict airline passenger satisfaction using the **Random Forest Classification** algorithm. The analysis follows a complete machine learning workflow, including data preprocessing, train-validation-test splitting, hyperparameter tuning with GridSearchCV and PredefinedSplit, model evaluation, feature importance analysis, and business recommendations.

The project also compares the performance of a **Random Forest Classifier** against a **Decision Tree Classifier** to demonstrate how ensemble learning improves prediction accuracy and reduces overfitting.

---

# Dataset

**Dataset Name:** Invistico_Airline.csv

**Target Variable:**
- satisfaction

The dataset contains airline passenger survey responses, demographic information, travel details, and service quality ratings used to predict customer satisfaction.

---

# Project Objectives

The objectives of this project are to:

- Load and preprocess airline customer satisfaction data.
- Encode categorical variables for machine learning.
- Split the dataset into Training, Validation, and Testing sets.
- Prevent data leakage using PredefinedSplit.
- Optimize Random Forest hyperparameters using GridSearchCV.
- Build and evaluate a Random Forest Classification model.
- Compare Random Forest performance with a Decision Tree model.
- Identify the most important features affecting customer satisfaction.
- Provide business recommendations for airline management.

---

# Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn

---

# Machine Learning Models

- Decision Tree Classifier
- Random Forest Classifier

---

# Hyperparameter Tuning

GridSearchCV was used together with PredefinedSplit to identify the best Random Forest configuration without introducing test data leakage.

The tuning process optimized:

- n_estimators
- max_depth
- min_samples_leaf
- criterion
- max_features

---

# Model Evaluation Metrics

The models were evaluated using:

- Accuracy
- Precision
- Recall
- F1 Score
- Confusion Matrix
- ROC Curve
- ROC AUC Score
- Classification Report

---

# Feature Importance

Random Forest feature importance was extracted to determine the variables with the greatest influence on passenger satisfaction.

The top-ranked features provide valuable insights into the airline services that most strongly impact customer experience.

---

# Business Insights

The analysis shows that customer satisfaction is influenced by multiple service quality factors.

The Random Forest model captures complex relationships among these variables and provides more reliable predictions than a single Decision Tree.

Improving the highest-ranked service attributes can significantly enhance passenger satisfaction and customer retention.

---

# Executive Recommendations

- Prioritize investment in the most important service quality factors.
- Improve in-flight entertainment and Wi-Fi quality.
- Improve seat comfort and cabin cleanliness.
- Reduce flight delays through better operational planning.
- Strengthen customer service training.
- Use predictive analytics to identify dissatisfied passengers before travel.
- Monitor customer feedback continuously and retrain the model periodically.

---

# Project Workflow

1. Import required libraries.
2. Load the dataset.
3. Perform Exploratory Data Analysis (EDA).
4. Handle missing values and duplicates.
5. Encode categorical variables.
6. Split the dataset into Train, Validation, and Test sets.
7. Perform hyperparameter tuning using GridSearchCV and PredefinedSplit.
8. Train the optimized Random Forest model.
9. Train the Decision Tree baseline model.
10. Evaluate both models.
11. Compare model performance.
12. Analyze feature importance.
13. Generate business insights and recommendations.

---

# Installation

Install the required packages using:

```bash
pip install pandas numpy matplotlib scikit-learn
```

---

# Repository Structure

```
Random_Forest_Airline_Project/

│── random_forest_airline.ipynb
│── Invistico_Airline.csv
│── README.md
```

---

# Future Improvements

- Apply XGBoost and LightGBM for comparison.
- Perform advanced feature engineering.
- Deploy the trained model as a web application.
- Automate model retraining using new customer data.
- Monitor production performance using MLOps tools.

---

# Conclusion

The Random Forest Classification model successfully predicts airline customer satisfaction while reducing overfitting compared to a Decision Tree model. Hyperparameter tuning with GridSearchCV and PredefinedSplit improved model performance, and feature importance analysis identified the key drivers of customer satisfaction.

The results provide practical, data-driven recommendations that airline management can use to improve customer experience and increase passenger retention.

---

## Author

**Abba Saminu**

AI/ML Project – Random Forest Classification Evaluation
