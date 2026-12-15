# Campaign Response Predictor
Learning project: rank bank-campaign contacts by likelihood of term-deposit subscription.

## Run
1. python -m venv .venv ; .venv\Scripts\activate
2. pip install -r requirements.txt
3. Put bank-additional-full.csv in data/raw/ (see DATA.md)
4. Run notebooks/01_eda.ipynb top to bottom.

## Result
Logistic regression: AP lift 1.55x on validation, 0.98x on test (ROC-AUC 0.466).
Prevalence drifted 0.056 -> 0.107 -> 0.385, so the model did not generalise to the test period.
Not for real marketing or banking decisions. See reports/findings.md and reports/decision.md.
