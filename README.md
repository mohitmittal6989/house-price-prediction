# 🏠 House Price Prediction

## Overview
This project predicts house sale prices using Machine Learning techniques. It includes data preprocessing, exploratory data analysis (EDA), feature engineering, and regression modeling to estimate property values based on various housing features.

## Problem Statement
Accurately estimating house prices is important for buyers, sellers, and real-estate businesses. The objective of this project is to build a predictive model that can estimate house prices from property attributes.

## Dataset
The dataset contains various housing features such as:

- Lot Area
- Number of Rooms
- Year Built
- Neighborhood
- Overall Quality
- Garage Information
- Sale Price (Target Variable)

## Project Workflow

### 1. Data Preprocessing
- Loaded dataset using Pandas
- Removed unnecessary columns
- Handled missing values
- Encoded categorical variables

### 2. Exploratory Data Analysis
- Correlation Heatmap
- Feature Distribution Analysis
- Categorical Feature Visualization
- Missing Value Analysis

### 3. Feature Engineering
- One-Hot Encoding
- Numerical Feature Selection
- Data Cleaning

### 4. Model Training
The following regression models were trained and evaluated:

- Linear Regression
- Support Vector Regressor (SVR)
- Random Forest Regressor

### 5. Evaluation Metric
- Mean Absolute Percentage Error (MAPE)

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-Learn

## Project Structure
House-Price-Prediction/
│
├── House_Price_Prediction.ipynb
├── dataset/
├── README.md
└── requirements.txt

## Results
Multiple regression models were compared to identify the most accurate approach for house price prediction. Random Forest and Linear Regression demonstrated strong predictive performance.

## Future Improvements

- Hyperparameter Tuning
- XGBoost Implementation
- Deployment using Flask/Streamlit
- Feature Selection Optimization

## Author
Mohit Mittal
