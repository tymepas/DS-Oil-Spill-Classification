# Oil Spill Classification (Data Science Project)

## Project Overview
This project focuses on classifying oil spills using machine learning techniques.
The dataset contains satellite-based features, and the goal is to predict whether
a given observation corresponds to an oil spill.

## Objectives
- Perform exploratory data analysis (EDA)
- Handle class imbalance
- Train a Random Forest classifier
- Evaluate model performance using appropriate classification metrics
- Analyze feature importance

## Folder Structure
- notebooks/: Jupyter notebooks for analysis and modeling
- data/: Raw dataset
- visuals/: Saved plots and figures
- requirements.txt: Required Python libraries

## Models Used
- Random Forest Classifier

## Evaluation Metrics
- Accuracy
- Precision, Recall, F1-score
- ROC-AUC

## Notes
The dataset is highly imbalanced, so class weighting and ROC-AUC are emphasized
over accuracy.
