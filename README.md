# AB_NYC Airbnb Price Prediction

This project explores Airbnb listing prices in New York City using the AB_NYC_2019 dataset. The notebook demonstrates a full machine learning workflow, from data cleaning and exploratory analysis to model training, hyperparameter tuning, and evaluation.

## Project Objective

The goal is to predict the nightly price of an Airbnb listing based on features such as:

- neighbourhood group and neighbourhood
- latitude and longitude
- room type
- minimum nights
- number of reviews
- availability over the year
- calculated host listings count

## Dataset

The analysis uses the AB_NYC_2019 dataset, which contains Airbnb listing information for New York City.

## Project Structure

- ab_nyc.ipynb — the main Jupyter notebook containing the full analysis
- AB_NYC_2019.csv — the dataset used for modeling and evaluation

## Workflow

1. Load and inspect the dataset
2. Clean missing values and remove irrelevant identifier columns
3. Perform exploratory data analysis and visualize key patterns
4. Detect and handle outliers using z-score analysis and log transformations
5. Remove invalid zero-price entries
6. Prepare features for regression modeling
7. Train and compare multiple models
8. Tune the best-performing model and evaluate performance

## Models Evaluated

The notebook compares several regression models, including:

- Linear Regression
- Lasso Regression
- Ridge Regression
- Support Vector Regressor (SVR)
- Random Forest Regressor
- XGBoost Regressor

## Results

The best-performing model in the notebook was the XGBoost Regressor, achieving approximately:

- R-squared (R²): 0.4784
- Root Mean Squared Error (RMSE): 77.10

This shows that the selected features explain a meaningful portion of the variation in Airbnb prices, although there is still room for improvement.

## Data Preparation Highlights

Key preprocessing steps included:

- removing columns such as id, name, host_id, and host_name
- handling missing values
- identifying outliers in the target variable and related numerical features
- applying log transformations to reduce skewness
- filtering out rows with zero price values

## Technologies Used

This project uses Python libraries commonly used in data science and machine learning, including:

- pandas
- numpy
- matplotlib
- seaborn
- scikit-learn
- xgboost

## How to Run

1. Open the notebook in Jupyter Notebook or VS Code.
2. Ensure the dataset file is available in the same folder as the notebook.
3. Run the cells in order.

## Summary

This project is a practical example of a regression workflow for real-world data. It highlights how careful preprocessing, feature engineering, and model selection can improve predictive performance.
