# Early-Stage Diabetes Risk

Individual

## Problem

Predict early-stage diabetes risk from a symptom questionnaire. The model's value is not only its
accuracy but which symptoms it weights — a clinician has to be able to read the coefficients.

## Approach

Train–test split **before** any preprocessing, so nothing leaks into the transforms → a
majority-class baseline first, so later numbers mean something → feature engineering → L1 vs L2
across a grid of `C` → test evaluation with ROC, then read the fitted coefficients.

## Results

Accuracy 0.92 · **Test AUC 0.987**, with L2 regularisation at C = 0.1.

The strongest coefficients are the symptoms a clinician would expect — polyuria, polydipsia,
sudden weight loss — which is the check that the model learned the problem rather than an
artefact of the questionnaire.

The test errors are lopsided: 7 false negatives against 1 false positive. For a screening tool
that is the costlier direction, and it is where the next iteration should spend its threshold
budget.

## Data

Early Stage Diabetes Risk Prediction dataset (UCI). Not included.
