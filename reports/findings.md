# Campaign Response Predictor - held-out evaluation
Model: logistic regression (run_002). Threshold: top 10% budget; frozen probability cut-off 0.2269.

| Metric | Validation | Test |
|---|---|---|
| Prevalence | 0.107 | 0.385 |
| AP | 0.165 | 0.376 |
| AP lift vs prevalence | 1.55x | 0.98x |
| ROC-AUC | 0.607 | 0.466 |
| Brier | 0.099 | 0.319 |
| Top-10% precision | 0.217 | 0.405 |
| Top-10% recall | 0.204 | 0.105 |
| Frozen-threshold contacted share | 0.100 | 0.089 |

## Why accuracy misleads
Predicting "no" for everyone scores 61.5% accuracy on test and finds no subscribers.

## Limitations
- Test prevalence (0.385) is far from training prevalence (0.056): strong drift over 2008-2010.
- No customer ID, so repeat contacts across blocks cannot be ruled out.
- Feature importance is association, not causation. Slice gaps are observed, not causal or proven unfair.
- No tuning was done after viewing test results.
