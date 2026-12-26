
# Obesity Level Classification Using Machine Learning

## Overview

This collaborative academic project compares machine learning models for predicting obesity levels using 2,111 observations from Mexico, Peru, and Colombia. The dataset contains demographic, dietary, physical, and lifestyle variables associated with seven categories: insufficient weight, normal weight, overweight levels I and II, and obesity types I, II, and III.

The objectives are to identify the strongest-performing classifier and the variables most associated with obesity level.

## Methodology

Implemented in R, the analysis includes exploratory data analysis, categorical encoding, min-max feature scaling, random forest feature importance, hyperparameter tuning, model performance comparison, 70/30 train-test evaluation, and cross-validation. Nine classification models were evaluated:

- Multinomial logistic regression
- Support vector machine
- Gaussian Naive Bayes
- Kernel density estimation Naive Bayes
- K-Nearest Neighbors
- Classification tree
- Bagging
- Random forest
- Boosting

## Key Findings

- Boosting achieved over **96%** classification accuracy in the reported evaluation, demonstrating strong ensemble-tree performance.
- KDE Naive Bayes achieved **72.83%** accuracy, outperforming Gaussian Naive Bayes at **63.82%**.
- Random forest variable importance identified weight, height, age, vegetable consumption frequency, and gender as the strongest predictors.
- Portions of the tuning and feature-selection process used the evaluation data, so the reported accuracies may be optimistic and should be validated with unseen data.
- Results describe model performance and associations, not causal effects.

## Project Files

- [R Markdown analysis](Obesity_Classification_Code.Rmd)
- [Obesity dataset](ObesityDataSet_raw_and_data_sinthetic.csv)
- [HTML project report](Obesity_Classification_Report.html)

## How to Run

Open `Obesity_Classification_Code.Rmd` in RStudio and knit it to HTML. Keep the CSV in the project directory and update the `read.csv()` path if needed. Required packages include `ggplot2`, `randomForest`, `glmnet`, `nnet`, `caret`, `e1071`, `klaR`, `class`, `rpart`, `rpart.plot`, `ipred`, and `adabag`.
