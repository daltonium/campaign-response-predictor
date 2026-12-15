# Phase 3 decision
Selected: logistic regression (unweighted), top-10% contact budget.
- Validation AP: logreg 0.165, RF 0.179, HGB 0.098 (prevalence 0.107).
- Bootstrap 95% CI of RF-logreg AP difference: [-0.006, 0.035], includes zero.
- Brier: logreg 0.099 vs RF 0.489 (class weighting distorted probabilities).
- HGB ROC-AUC 0.480: learned patterns that did not hold in the later period.
- Dropping economic indicators lowered AP 0.165 -> 0.162, so they were retained.
- Threshold is stored with the contact fraction, because test prevalence (0.385)
  differs sharply from validation (0.107).
