
# Obesity Level Classification Using Machine Learning

## Overview

This collaborative academic project compares machine learning models for predicting obesity levels among 2,111 individuals from Mexico, Peru, and Colombia. The dataset contains demographic, dietary, physical, and lifestyle variables associated with seven categories: insufficient weight, normal weight, overweight levels I and II, and obesity types I, II, and III.

The objectives are to identify the strongest-performing classifier and the variables most associated with obesity level.

## Methodology

Implemented in R, the analysis includes exploratory data analysis, categorical encoding, min-max feature scaling, random forest feature importance, hyperparameter tuning, 70/30 train-test evaluation, and cross-validation. Nine classification models were evaluated:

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

- Boosting achieved **97.15%** test accuracy, while bagging achieved **96.52%** and the tuned support vector machine achieved **96.21%**.
- **Review discrepancy:** the logistic regression code output reports approximately **97.16%** accuracy, while the written summary reports **95.26%**. The summary also reports SVM accuracy of **93.36%**, while the tuned code reports **96.21%**.
- Gaussian Naive Bayes achieved **63.82%**, while KDE Naive Bayes improved performance to **72.83%**.
- Random forest variable importance identified weight, height, age, vegetable consumption frequency, and gender as the strongest predictors.
- Results are based on a holdout evaluation and should be validated with additional data; they describe associations, not causal effects.

## Project Files

- [R Markdown analysis](Obesity_Classification_Code.Rmd)
- [Obesity dataset](ObesityDataSet_raw_and_data_sinthetic.csv)
- [HTML project report](Obesity_Classification_Report.html)

## How to Run

Open `Obesity_Classification_Code.Rmd` in RStudio and knit it to HTML. Keep the CSV in the project directory and update the `read.csv()` path if needed. Required packages include `ggplot2`, `psych`, `randomForest`, `glmnet`, `nnet`, `caret`, `e1071`, `klaR`, `class`, `rpart`, `rpart.plot`, `ipred`, and `adabag`.
