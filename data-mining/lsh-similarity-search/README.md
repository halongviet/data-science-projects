# Cosine-Similarity LSH Recommendation System

Group of 3 · Hai Nguyen, Viet Ha, Yiming Zhao

## Problem

Comparing every pair of documents is quadratic and does not survive a real corpus. LSH trades
exactness for speed: hash documents so similar ones collide, then verify only the collisions.

## Approach

```
20 Newsgroups (11,314 articles)
  → strip headers, footers, quotes
  → TF-IDF, 10,000 dimensions
  → 1,024 random hyperplanes → a 1,024-bit signature per article
  → split signatures into bands → hash each band to an integer
  → articles sharing any band value become candidates
  → verify by cosine similarity → top N
```

## Results

At **256 bands** and a **0.1 threshold**, retrieved neighbours are both highly similar and share
the query's newsgroup label — real topical neighbours, not hash accidents.

The band geometry is the whole trade-off: true positive rate falls sharply as the threshold and
rows per band grow. Wider bands mean stricter collisions, fewer candidates, more real neighbours
missed.

## Attribution

My part was the **banding and index layer** — the stage between raw signatures and a queryable
structure: splitting each signature into bands and rows, converting band bits to integers,
organising them into dictionaries, and providing the lookup interface the query pipeline calls.

Hai Nguyen handled loading, TF-IDF and hyperplane hashing. Yiming Zhao built the query pipeline,
ran the TPR/FNR evaluation and wrote the report. The written report itself is a joint deliverable
and is not published here.

## Data

20 Newsgroups, via `sklearn.datasets.fetch_20newsgroups`. Not included.
