# Pune House Price Prediction – Machine Learning Project
About the Project

This project focuses on predicting house prices in Pune using machine learning.

Real estate data is often messy — prices appear in Lakhs or Crores, area values come in different formats, and many entries are incomplete.
The main goal of this project was to clean such real-world data and build a model that can generate reasonable price estimates.

## Why This Project

House price prediction is commonly taught using clean datasets, which does not reflect real industry data.

In this project, the dataset contained:

prices written as text (e.g., “1.2 Cr”, “75 L”)

missing values

inconsistent area formats

The intention was to understand how machine learning works in practical scenarios, not just in ideal conditions.

## Dataset

The dataset contains approximately 1200 residential property records from Pune.

Each record represents a property listing and includes details such as:

house area

price information

basic property attributes

Since the dataset was not directly usable, multiple preprocessing steps were required.

## Data Cleaning and Preparation

To make the dataset suitable for modeling, the following steps were performed:

standardized column names

merged carpet area and built-up area into a single feature

converted price values from Lakhs and Crores into numeric format

removed invalid and missing records

applied log transformation to reduce price skewness

created a price-per-square-foot feature

removed extreme outliers using the IQR method

These steps significantly improved data quality and model reliability.

## Feature Engineering

One of the most important engineered features in this project is price per square foot, which strongly influences property valuation.

Final features used:

area in square feet

price per square foot

Target variable:

log-transformed house price

## Model

A Linear Regression model was used as the baseline approach.

The dataset was split into:

80% training data

20% testing data

Despite being a simple model, it performs well when supported by strong preprocessing and feature engineering.

## Model Performance

The trained model achieved an R² score of approximately 0.81, indicating a strong relationship between selected features and house prices.

## Example prediction:

Estimated property price ≈ ₹96 Lakhs
What I Learned

Through this project, I gained practical experience in:

working with messy real-world datasets

writing custom data cleaning functions

handling outliers logically

applying feature engineering techniques

building and evaluating an end-to-end ML pipeline

## Results
- Linear Regression R² Score: ~0.81
- This means the model explains around 81% of the variance in house prices.


## Future Improvements

include location-based features

train advanced models such as Random Forest or XGBoost

deploy the model using Streamlit

integrate live property listing data

## Tools and Technologies

Python

Pandas

NumPy

Matplotlib

Scikit-learn

Jupyter Notebook
