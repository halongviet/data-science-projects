# PCA and SVD from First Principles

Individual · the task scaffolding came with the course assignment; the implementations are mine.

PCA derived by hand, then checked against the library: standardise → eigendecomposition of the
covariance matrix → fix the sign convention so loadings are comparable → sort by eigenvalue and
plot explained variance → confirm against `sklearn.decomposition.PCA` → project onto the first
three components. Then the same exercise with SVD.

## Data

Provided with the exercise. Not included.
