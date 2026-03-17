# Learning Summary

## What This Project Covers

- train/test splitting with class stratification
- mixed-type preprocessing with `ColumnTransformer`
- imputing missing data inside a pipeline
- hyperparameter tuning with `GridSearchCV`
- confusion-matrix and classification-report evaluation
- model comparison across Random Forest and Logistic Regression

## Main Takeaways

- Keep preprocessing and modeling inside one pipeline.
- Mixed numeric and categorical data should be handled explicitly by column type.
- Compare more than one model family on the same problem.
- Feature importance and coefficients can help interpretation, but they are not causal proof.
