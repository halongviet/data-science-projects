# ASL Recognition — CNN from Scratch

Individual

## Problem

Recognise American Sign Language letters from photographs, using a convolutional network built
and tuned from scratch rather than a pre-trained backbone.

## Approach

Split the image set → define the architecture and preprocessing → tune **learning rate**,
**dropout** and **optimizer** one at a time, measuring validation accuracy for each rather than
changing several at once → train on the winning configuration → evaluate on a held-out test set →
run the trained model live on webcam frames.

## Results

Best configuration: learning rate 0.001, dropout 0.2, Adam.
**Validation 0.944 · Test 0.957.**

Optimizer choice dominated: the weakest setting peaked at 0.633 validation accuracy against 0.944
for Adam — a bigger swing than either the learning rate or the dropout sweep produced.

## What's here

`asl_cnn.ipynb` — sweeps, training, evaluation. `webcam_demo.ipynb` — live inference.

## Data

Sign-language photographs collected by the class. Not included — the set contains images
contributed by other students.
