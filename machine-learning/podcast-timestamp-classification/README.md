# Podcast Speaker Timestamp Classification

Individual

## Problem

Given a podcast episode, mark which speaker is talking at each point in time — no transcript,
working from the audio signal alone.

## Approach

Segment two episodes and align them to hand-made timestamp labels → acoustic features with
`librosa` (MFCC, pitch, spectral centroid) → LSTM classifier in PyTorch → semi-supervised
learning over the unlabelled remainder → resynthesise audio from the predicted segmentation, as a
check that the model split the episode where a listener would.

## Results

Accuracy 0.936 · Precision 0.936 · Recall 0.936 · F1 0.936

## Data

Two podcast episodes. **The audio is not included** — third-party content, not mine to
redistribute. The label CSVs in `labels/` are my own annotations, so the labelling scheme stays
reproducible.
