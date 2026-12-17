### Red Wine Quality Prediction

## Project Overview

This project investigates whether the chemical properties of red wine can be used to predict its quality score.

Prediction Question: Can the chemical characteristics of red wine predict its quality rating?

## Dataset
This dataset comes from the UCI Machine Learning Repository. It is the Wine Quality Dataset, and this project only looks at the red wines. 

https://archive.ics.uci.edu/dataset/186/wine+quality

It contains 1,599 observations of red wine, 11 numerical chemical properties as predictors, and a numerical target variable, quality. 

Quality represents the wine quality score, ranging from 3 to 8. The chemical measurements include alcohol, acidity, chlorides, and more.

Data Cleaning: The original dataset used a semicolon delimiter and was saved as a standard CSV file for the project. There were no missing values in checking, and that description is also included in UCI's description of the dataset.



## Modeling 

This project uses Path B from the Final Model Project options: Decision Tree Regressor.

First, a Linear Regression model was fitted as the baseline. Then, a Decision Tree Regressor was investigated by tuning two parameters:

max_depth: Tested values of 2, 4, 8, and no depth limit.

min_samples_leaf: Tested values of 1, 5, 10, and 20.

Root Mean Squared Error (RMSE) was used to evaluate model performance. Lower RMSE indicates better predictions.

The selected Decision Tree settings were:

- Maximum depth setting: max_depth=4

- Minimum samples leaf setting: min_samples_leaf=10

The data was divided into training, validation, and test sets using a 60/20/20 split. The test set was reserved for final model evaluation.


## Main Finding

The Linear Regression baseline performed better than the tuned Decision Tree on the test set. Although the Decision Tree was tuned using validation RMSE, it did not outperform the simpler baseline on unseen test data. This suggests that the more complex Decision Tree did not improve prediction accuracy for this dataset.

## Final Model Comparison

|Model | Settings|Test RMSE |
|:-----|:-----|:-----|
| Linear Regression|Default | 0.619|
|Decision Tree Regressor|max_depth=4, min_samples_leaf=10 | 0.676|

Result: Linear Regression achieved the lower test RMSE and was the better-performing model on the held-out test data.

## Repository Contents

wine_quality_analysis.ipynb – Completed notebook containing the code, model investigations, visualizations, and written explanations.

winequality-red.csv – Red wine quality dataset used in the analysis.

Final_Project_Model_Options.pdf - Project Instructions

README.md – Project overview, dataset information, modeling approach, and results.
