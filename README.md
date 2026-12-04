GDP Data Extraction and Processing with Machine Learning
Project Overview

This project focuses on extracting India's GDP data from the World Bank API, cleaning and analyzing the data, visualizing GDP trends, and developing machine learning regression models to predict GDP.

Objectives
Extract India's GDP data using the World Bank API.
Clean and process the dataset using Pandas.
Perform Exploratory Data Analysis (EDA).
Visualize India's GDP growth.
Train and compare machine learning regression models.
Evaluate model performance using MAE, RMSE and R².
Technologies Used
Python
Google Colab
Requests
Pandas
NumPy
Matplotlib
Scikit-learn
XGBoost
World Bank API
Project Workflow
Data extraction
Data cleaning
Exploratory Data Analysis
Data visualization
Feature engineering
Machine learning model development
Model evaluation
Results comparison
Machine Learning Models
Linear Regression
Random Forest Regressor
XGBoost Regressor
Model Evaluation

The improved experiment using Previous_GDP as an input feature produced the following results:

Model	MAE (USD)	RMSE (USD)	R²
Linear Regression	134.17 billion	176.75 billion	0.880
Random Forest	1.035 trillion	1.154 trillion	-4.099
XGBoost	1.063 trillion	1.179 trillion	-4.325

Linear Regression performed best in this experiment.

Note: The improved experiment uses actual previous-year GDP values for the test observations. It represents one-step-ahead prediction and should not be interpreted as a validated multi-year future forecast.

Key Learnings
Working with REST APIs and JSON data.
Data cleaning and preprocessing.
Exploratory Data Analysis.
Data visualization.
Regression algorithms.
Feature engineering.
Model evaluation and comparison.
Limitations
The initial model used only Year as an input feature.
The dataset contains a limited number of annual observations.
The models do not include other economic indicators.
Further validation is required before using the model for future GDP forecasting.
Future Improvements
Include population, inflation, exports and imports.
Explore time-series forecasting techniques.
Perform hyperparameter tuning.
Validate predictions using rolling time-based testing.
Dataset Source

World Bank Open Data:

https://data.worldbank.org/indicator/NY.GDP.MKTP.CD?locations=IN

