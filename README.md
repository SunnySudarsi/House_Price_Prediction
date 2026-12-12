# House_Price_Prediction
An end-to-end House Price Prediction project using Python and Machine Learning. Includes data preprocessing, EDA, feature engineering, and regression models such as Linear Regression, Random Forest, Gradient Boosting, and XGBoost, with GridSearchCV for hyperparameter tuning. XGBoost achieved the best R² score of 0.909.
# 🏡 House Price Prediction Using Machine Learning

## 📌 Project Overview

This project focuses on developing a Machine Learning model to predict house selling prices based on various property characteristics, including location, living area, overall quality, number of rooms, garage capacity, basement area, and other structural features.

The project follows an end-to-end Machine Learning workflow, from data preprocessing and exploratory data analysis to model building, evaluation, and hyperparameter optimization.

## 🎯 Objectives

- Predict house prices using Machine Learning regression algorithms.
- Understand the relationship between property features and selling prices.
- Perform data cleaning and exploratory data analysis.
- Compare multiple regression algorithms.
- Optimize model performance using GridSearchCV.
- Identify the best-performing model for house price prediction.

## 📊 Dataset Description

- Total Records: 1,460
- Total Features: 81
- Target Variable: `SalePrice`

The dataset contains information about property location, building quality, living area, garage, basement, bathrooms, rooms, and other housing characteristics.

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- XGBoost
- Jupyter Notebook

## ⚙️ Project Workflow

1. Problem Understanding
2. Data Collection and Loading
3. Data Understanding
4. Data Cleaning and Missing Value Treatment
5. Exploratory Data Analysis (EDA)
6. Feature Engineering
7. Categorical Feature Encoding
8. Train-Test Split
9. Feature Scaling
10. Model Building
11. Model Evaluation
12. Model Comparison
13. Hyperparameter Tuning using GridSearchCV
14. Best Model Selection
15. Customer Recommendations

## 🤖 Machine Learning Algorithms

The following regression algorithms were implemented:

1. Linear Regression
2. Decision Tree Regressor
3. Random Forest Regressor
4. Gradient Boosting Regressor
5. XGBoost Regressor

## 📈 Model Performance

The models were evaluated using:

- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- R² Score

| Algorithm | R² Score |
| --- | ---: |
| Linear Regression | 0.648 |
| Decision Tree Regressor | 0.780 |
| Random Forest Regressor | 0.893 |
| Gradient Boosting Regressor | 0.892 |
| XGBoost Regressor | 0.909 |

**Best Model: XGBoost Regressor**

XGBoost achieved the highest R² score of 0.909, with an MAE of 17,054 and RMSE of 26,418, making it the best-performing model in this project.

## 🔍 Key Insights

- Overall Quality has a strong positive relationship with house prices.
- Ground Living Area significantly influences property value.
- Neighborhood plays an important role in determining selling prices.
- Garage capacity and basement area also contribute to house prices.
- Ensemble learning algorithms performed better than Linear Regression.

## ⚡ Hyperparameter Optimization

GridSearchCV with 5-fold cross-validation was implemented to optimize Random Forest and XGBoost models.

This helped identify suitable parameter combinations and evaluate model generalization performance.

## 💡 Business Applications

- Helps buyers estimate house prices.
- Supports property price comparison.
- Helps customers make informed purchasing decisions.
- Provides insights into important property valuation factors.

## 📂 Project Structure

``` text
House-Price-Prediction/
│
├── House_Price_Prediction.ipynb
├── data.csv
└── README.md
```

## 🚀 Conclusion

This project demonstrates an end-to-end Machine Learning regression workflow for house price prediction. After implementing and comparing multiple regression algorithms, XGBoost Regressor achieved the best predictive performance with an R² score of 0.909.

The project strengthened practical understanding of data preprocessing, EDA, feature engineering, regression algorithms, model evaluation, and hyperparameter optimization.

---

**Project Domain:** Data Science | Machine Learning | Regression
