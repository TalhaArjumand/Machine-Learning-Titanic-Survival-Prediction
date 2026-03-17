# Runbook

## Create a virtual environment

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

## Launch the notebook

```bash
jupyter notebook
```

Open `Practice Project-v1.ipynb` and run the notebook from top to bottom.

## Expected Workflow

- load the Titanic dataset
- define target and selected features
- split train and test sets with stratification
- preprocess numeric and categorical columns separately
- tune a Random Forest pipeline with cross-validation
- inspect confusion matrices and classification reports
- compare Random Forest against Logistic Regression
