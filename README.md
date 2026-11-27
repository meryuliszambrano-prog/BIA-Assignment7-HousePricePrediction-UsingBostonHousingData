# BIA Assignment 7 – House Price Prediction Using Boston Housing Data

**Course:** Introduction to AI – Diploma in Business Intelligence Analyst, Willis College
**Author:** Meryulis Zambrano

## Project Overview
This assignment builds a supervised machine learning regression model that predicts **house prices** with the Boston Housing dataset. The model is a **Random Forest Regressor** from scikit-learn.

## Dataset
- **Source:** Boston Housing dataset (506 rows, 13 features, no missing values)
- **Target:** `MEDV` – median value of owner-occupied homes in $1,000s
- **Note:** `load_boston()` was removed from scikit-learn in version 1.2. As scikit-learn recommended, the same data was loaded from the original source (Carnegie Mellon University StatLib).
- **Feature types:** `CHAS` is categorical (0/1) and `RAD` is a discrete index. All the other features and the target are continuous.

## Steps
1. **Imports** – pandas, NumPy, Matplotlib, Seaborn and scikit-learn.
2. **Data Collection and Loading** – loaded the data into a pandas DataFrame.
3. **Quick Check of Data** – `.head()`, `.info()` and `.describe()`.
4. **EDA and Data Preprocessing** – checked for null values and created scatter plots of the features vs `MEDV`, using a custom function to automate the plots.
5. **ML Model Training** – 80/20 train/test split (`random_state=42`) and trained a `RandomForestRegressor`.
6. **Model Evaluation** – calculated RMSE and R-squared on the test set and tested different `n_estimators` and `max_depth` values (parameter tuning).
7. **Model Prediction** – predicted the price of a new house from hypothetical feature values.

## Results
| Metric | Value |
|---|---|
| | RMSE | R-squared |
|---|---|---|
| Default model | ≈ 2.81 | ≈ 0.89 |
| Final model (`n_estimators=50`, `max_depth=10`) | ≈ 2.74 | ≈ 0.90 |

- The final model explains about **90%** of the variation in house prices.
- Parameter tuning gave only a small improvement over the default model.
- `RM` and `LSTAT` are the most important features (feature importance).
- `RM` (average rooms) has a positive relationship with price. `LSTAT` (% lower status population) has a negative relationship with price.

**New house prediction (final model):** about **$21,800** (MEDV ≈ 21.8).

## Files
- `Lesson_7_assignment_Meryulis.ipynb` – Google Colab notebook
- `Lesson_7_assignment_Meryulis.ipynb - Colab.pdf` – notebook and report exported as PDF with outputs

## Tools
Python, Google Colab, pandas, NumPy, Matplotlib, Seaborn, scikit-learn
