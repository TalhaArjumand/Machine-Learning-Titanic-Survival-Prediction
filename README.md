# Machine Learning Titanic Survival Prediction

This repository contains the IBM practice project notebook on Titanic survival prediction using preprocessing pipelines, `GridSearchCV`, Random Forest, and Logistic Regression.

## Contents

- `Practice Project-v1.ipynb`: completed notebook with filled exercise cells
- `requirements.txt`: package versions used in the notebook
- `RUNBOOK.md`: quick setup and execution instructions
- `LEARNING_SUMMARY.md`: compact summary of the project
- `TITANIC_TRADING_MAPPING.md`: project ideas mapped to an ICT/SMC-style trading workflow
- `EXERCISE_NOTES.md`: short notes on the completed exercises
- `MODEL_COMPARISON.md`: Random Forest vs Logistic Regression notes
- `PRACTICAL_APPLICATIONS.md`: where this workflow applies beyond Titanic
- `FEATURE_IMPORTANCE_NOTES.md`: caution notes on model interpretation
- `notes/`: unit-by-unit study notes

## Notes

- `notes/unit-1.md`: end-to-end preprocessing, tuning, and Random Forest evaluation
- `notes/unit-2.md`: Logistic Regression comparison and interpretation

## Project Goal

Build an end-to-end classification workflow on mixed numeric and categorical data, then compare two model families inside the same preprocessing pipeline.

## Core Workflow

1. Load the Titanic dataset.
2. Select relevant passenger features and the survival target.
3. Split train and test sets with stratification.
4. Build separate preprocessing pipelines for numeric and categorical columns.
5. Combine them with a `ColumnTransformer`.
6. Tune a Random Forest pipeline with `GridSearchCV`.
7. Evaluate the model with a classification report and confusion matrix.
8. Inspect feature importance.
9. Swap in Logistic Regression and compare the results.
