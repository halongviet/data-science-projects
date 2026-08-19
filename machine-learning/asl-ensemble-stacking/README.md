# ASL Recognition — Stacked Transfer Learning

Group project

## Problem

The same task as [asl-recognition-cnn](../asl-recognition-cnn), from the other direction: use
pre-trained backbones as feature extractors and learn how to combine them.

## Approach

Four stages, each testing a different claim: (1) ResNet, DenseNet and EfficientNet features into
a Random Forest; (2) those models against a *transformed* validation set, to see whether they
survive distribution shift; (3) on-the-fly augmentation during training; (4) augmentation with an
expanded dataset. The final model averages the three backbones' class probabilities into a Random
Forest meta-learner.

## Results

| Model | Accuracy |
|---|---|
| ResNet → Random Forest | 0.933 |
| DenseNet → Random Forest | 0.950 |
| EfficientNet → Random Forest | 0.964 |
| **Averaged probabilities → Random Forest** | **0.989** |

Averaging beat the best single backbone by 2.5 points — the three models' errors were different
enough to cancel.

## Attribution

All members collected data, discussed the methodology and tested candidate models in their own
notebooks. **Eric and I fixed the coding issues found in review and merged the individual stages
into the final team notebook**; Kim and Zhu wrote the methodology and results narrative. The
team's slides and contribution statement are joint deliverables and are not published here.

## Data

Sign-language photographs collected by the team. Not included, for the same reason as the
individual project.
