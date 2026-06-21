# House Price Prediction Analysis

## Project Overview

This project focuses on predicting house prices using machine learning techniques and conducting a complete data analysis workflow. The project covers data cleaning, exploratory data analysis, feature engineering, model development, and performance evaluation.

The primary objective is to understand the factors that influence house prices and build predictive models that can estimate property values based on housing characteristics.

## Objectives

- Analyze housing market data and identify key trends.
- Clean and preprocess the dataset.
- Handle missing values and outliers.
- Perform exploratory data analysis (EDA).
- Build machine learning models for price prediction.
- Evaluate model performance and interpret results.

## Dataset

The dataset contains information about residential properties and their corresponding sale prices. Various numerical and categorical features were used to understand how different property characteristics affect house prices.

## Exploratory Data Analysis

The following analyses were performed:

- Dataset overview and summary statistics
- Missing value analysis
- Distribution analysis of numerical variables
- Correlation analysis
- Feature relationship analysis
- Data visualization using charts and plots

The analysis helped identify important variables that influence house prices and provided insights into the structure of the dataset.

## Data Preprocessing

Several preprocessing techniques were applied to prepare the data for modeling:

### Missing Value Treatment
- Numerical missing values were handled using appropriate statistical methods.
- Categorical missing values were treated using suitable replacement techniques.

### Outlier Detection and Treatment
- Outliers were identified through visualization and statistical methods.
- The IQR method was used to manage extreme values.

### Feature Scaling
- Numerical features were standardized using StandardScaler.

### Categorical Encoding
- One-Hot Encoding was applied to categorical variables.

## Machine Learning Models

The following regression models were implemented:

### Linear Regression
A baseline regression model used to predict house prices and understand feature relationships.

### SGD Regressor
A gradient-based regression model used for performance comparison and predictive analysis.

## Key Business Questions

The project explored several analytical questions, including:

- How does house size influence sale price?
- What is the relationship between bedrooms and house prices?
- Which features have the strongest impact on property value?
- How do bathrooms affect house prices?
- Does neighborhood location significantly influence property prices?

## Results

The models were trained and evaluated using the processed dataset. The analysis demonstrated that factors such as property size, number of bathrooms, and location have a strong influence on house prices.

The project successfully completed an end-to-end machine learning workflow, from raw data preparation to predictive modeling.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-Learn
- Google Colab

## Project Structure

```text
House-Price-Prediction/
│
├── House_Price_Prediction_Analysis.ipynb
├── README.md
└── Dataset Files
