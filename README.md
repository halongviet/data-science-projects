# Data Science Projects

Projects and coursework from my **M.S. in Data Science** — data mining and machine learning.
Each folder has a short README with the problem, the approach and the result.

## Data Mining

| Project | What it does | Stack |
|---|---|---|
| [churn-analysis](data-mining/churn-analysis) | Predicts telecom customer churn and sizes it in revenue, not headcount | pandas, scikit-learn |
| [lsh-similarity-search](data-mining/lsh-similarity-search) | Near-duplicate document search with Locality Sensitive Hashing | NumPy, scikit-learn |
| [amazon-book-recommender](data-mining/amazon-book-recommender) | Rating prediction on book reviews, including SVD written from scratch | Surprise, NumPy |
| [pca-svd-exercises](data-mining/pca-svd-exercises) | PCA and SVD derived by hand, checked against scikit-learn | NumPy |
| [lsh-exercises](data-mining/lsh-exercises) | Shingling, MinHash and permutation similarity, built step by step | NumPy |

## Machine Learning

| Project | What it does | Stack |
|---|---|---|
| [asl-ensemble-stacking](machine-learning/asl-ensemble-stacking) | Stacks three pre-trained vision backbones behind a Random Forest | PyTorch, scikit-learn |
| [asl-recognition-cnn](machine-learning/asl-recognition-cnn) | A CNN built and tuned from scratch, plus a live webcam demo | PyTorch, OpenCV |
| [podcast-timestamp-classification](machine-learning/podcast-timestamp-classification) | Labels podcast audio by speaker over time with an LSTM | librosa, PyTorch |
| [rossmann-sales-prediction](machine-learning/rossmann-sales-prediction) | Store sales forecasting across four model families | XGBoost, LightGBM, FastAI |
| [logistic-regression-diabetes](machine-learning/logistic-regression-diabetes) | Diabetes risk with regularised logistic regression | scikit-learn |

## Datasets are not included

Notebooks are committed with their outputs, so results read without running anything. The data is
deliberately absent: public datasets belong to their publishers and are named in each README
rather than redistributed, the sign-language images were photographed by the project team, the
podcast audio is third-party, and trained model binaries are reproducible from the notebooks.

**Long Viet Ha** — group projects name every member and state who did what.
