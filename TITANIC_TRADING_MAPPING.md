# Titanic Project Trading Mapping

This project maps well to a later-stage trading workflow because it combines preprocessing, model tuning, evaluation, and model comparison in one notebook.

## Strong Uses In Trading

- handle mixed feature types cleanly
- keep preprocessing inside the model pipeline
- tune hyperparameters without contaminating the test set
- compare interpretable and nonlinear model families
- inspect what each model seems to rely on

## Practical Recommendation

For trading, this project is a strong template for event-based tabular modeling. Replace passenger features with engineered setup features, keep the pipeline clean, and evaluate models on truly unseen future data.
