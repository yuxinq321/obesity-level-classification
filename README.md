
# Obesity Level Classification with Machine Learning

## Overview

This individual academic project compares machine learning models for predicting obesity levels among 2,111 individuals in Mexico, Peru, and Colombia. The dataset includes demographic, dietary, and lifestyle variables across seven obesity categories.

The goals are to identify the most accurate classifier and the factors most strongly associated with obesity levels.

## Methodology

Implemented in R, the project uses exploratory analysis, a 70/30 train-test split, feature encoding and scaling, random forest feature importance, and nine classification approaches, including logistic regression, SVM, Naive Bayes, KNN, and ensemble tree methods.

## Key Findings

- Boosting achieved the highest test accuracy at **97.15%**, outperforming the other evaluated models.
- Bagging achieved **96.52%** accuracy, followed by logistic regression at **95.26%** and the classification tree at **94.94%**.
- KDE Naive Bayes, KNN, and Gaussian Naive Bayes achieved 72.83%, 65.72%, and 63.82%, respectively.
- Random forest identified weight, height, age, vegetable consumption frequency, and gender as important predictors.
- Results describe model performance and associations, not causal effects.

## Project Files

- [R Markdown analysis](Obesity_Classification_Code.Rmd)
- [Obesity dataset](ObesityDataSet_raw_and_data_sinthetic.csv)
- [HTML project report](Obesity_Classification_Report.html)

## How to Run

Open `Obesity_Classification_Code.Rmd` in RStudio and knit it to HTML. Keep the CSV file in the project directory and install the R packages used for modeling and visualization, including `caret`, `glmnet`, `e1071`, `randomForest`, `rpart`, `ipred`, and `adabag`.
