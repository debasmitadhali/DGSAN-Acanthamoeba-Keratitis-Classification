# DGSAN: DIP-Guided Gated Spatial Attention Network

## Overview
DGSAN is a deep learning-based clinical decision-support system for classifying corneal infections using In Vivo Confocal Microscopy (IVCM) images.

It classifies images into four categories:
- Acanthamoeba Keratitis
- Fungal Keratitis
- Non-Specific Keratitis
- Healthy Cornea

## Methodology
- Image preprocessing and augmentation
- Hough Circle Transform for detecting circular structures
- Spatial attention using ResNet50
- Gated attention mechanisms
- 5-fold cross-validation

## Evaluation Metrics
- Accuracy
- Sensitivity
- Specificity
- Precision
- F1-score
- AUC

## Technologies
- Python
- Deep Learning
- ResNet50
- Image Processing
- Computer Vision

## Note
This project is intended for academic and research purposes. It is not a substitute for professional medical diagnosis.
