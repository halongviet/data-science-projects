# Rossmann Store Sales Prediction

Individual

## Problem

Forecast daily sales six weeks ahead for 1,115 drug stores — the Kaggle competition. Sales depend
on promotions, holidays, competitor proximity and store type, and the metric is RMSPE, which
punishes proportional rather than absolute error.

## Approach

Cleaning and feature engineering (calendar features, promotion and competition windows,
categorical encodings) → EDA → **four model families on the same features**: XGBoost, LightGBM, a
tree ensemble, and a FastAI neural network with entity embeddings → Kaggle submission → business
recommendations for store managers.

## Results

| Model | RMSPE |
|---|---|
| **XGBoost** | **0.122** |
| Tree ensemble | 0.123 |
| LightGBM | 0.129 |
| FastAI neural network | 0.159 |

Gradient boosting won and the neural network came last — on tabular retail data with strong
categorical structure, the embedding model never caught up.

## Data

[Kaggle: Rossmann Store Sales](https://www.kaggle.com/c/rossmann-store-sales). Not included.
