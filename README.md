# Used-Car-Regression-Model-
A regression model built to predict used car selling prices using features such as age, mileage, engine capacity, fuel type, and transmission. The project includes data cleaning, feature engineering, model evaluation, and key driver analysis to support accurate, data-driven pricing decisions.
Used Car Price Prediction – Regression Model

Capstone Project Module 3
Author: Amalina Yasmin Nugroho

**Overview**

This project builds a machine learning regression model to predict the selling price of used cars based on their characteristics. The goal is to support pricing transparency, reduce valuation errors, and provide data-driven insights for buyers, sellers, and automotive platforms.

**Business Problem**

Used car listings often show large price variations due to brand, age, mileage, and condition. Without a standardized valuation tool, market participants risk underpricing or overpricing.
This project aims to create a model that estimates fair selling prices and identifies key factors influencing valuation.

**Objectives**

1. Develop a predictive model to estimate used car prices.

2. Automate the price valuation process.

3. Identify the most influential features affecting selling price.

4. Provide actionable insights for business stakeholders.

**Dataset**

Each row represents a used car and its specifications.

Key features include:

1. Car Name

2. Year and Derived Age

3. KM Driven

4. Fuel Type

5. Transmission Type

6. Number of Owners

7. Selling Price (target variable)

Data checks were performed to identify unrealistic values, such as zero-price listings and extreme outliers.

**Analytical Approach**

1. Data cleaning and logical validation

2. Exploratory data analysis

3. Feature engineering (derived age, encoding categorical features, outlier treatments, scaling)

4. Model development using:

a. Linear Regression

b. Ridge and Lasso

c. Random Forest

d. Gradient Boosting

e. XGBoost --> best model 

5. Model evaluation using R², RMSE, and MAE

6. Feature importance analysis and SHAP interpretation

7. Business recommendation based on regression insights

**Modeling Summary**

Multiple regression models were evaluated, with the final model selected based on accuracy, generalization, and interpretability.

Build a dashboard (Looker/Streamlit) for real-time valuations.
