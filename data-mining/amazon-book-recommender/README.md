# Amazon Book Review Recommender

Individual · the task scaffolding came with the course assignment; the implementations are mine.

## Problem

Predict how a reader will rate a book, from a review corpus too large to hold comfortably in
memory.

## Approach

Ingest → **reservoir sampling** (a uniform sample in one pass, without knowing the stream length)
→ exploration and trimming of the long tail → matrix factorisation with Surprise, re-run under
different hyperparameters → **SVD implemented from scratch** on the same data.

## Results

| Model | Test RMSE |
|---|---|
| Surprise SVD, best tuning | 0.880 |
| SVD from scratch | 0.955 |

The gap is the interesting part: close enough to confirm the mechanics were understood, far
enough to show what the library's regularisation and optimisation buy.

## Data

Amazon book review dataset. Not included.
