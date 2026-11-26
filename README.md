# Dog Breed Classification

A deep learning project for classifying images of dogs into 120 different breeds using transfer learning with PyTorch.

## Overview

This project explores image classification using a dataset of 20,580 labelled images across 120 dog breeds.

A pretrained ResNet-50 model is used as a feature extractor, with a custom classification head trained to predict the breed of a dog from an image.

## Methodology

The classification pipeline consists of:

- Loading and preparing the labelled image dataset.
- Using a pretrained ResNet-50 as the feature extractor.
- Freezing the pretrained model parameters.
- Adding a custom classification head for the 120 breed classes.
- Evaluating the model on a held-out test dataset.

## Technologies

- Python
- PyTorch
- ResNet-50
- NumPy
- pandas
- OpenCV
- scikit-learn

## Results

The model was evaluated using classification metrics including accuracy, precision, recall and weighted F1 score.

| Metric | Result |
|---|---:|
| Test Accuracy | 75.51% |
| Weighted F1 Score | 74.83% |

These results demonstrate the application of transfer learning to a multi-class image classification problem.

## Repository Contents

The repository contains Jupyter notebooks documenting the implementation and experiments for the dog breed classification project.

## Future Improvements

Potential areas for further exploration include:

- Experimenting with different pretrained architectures.
- Fine-tuning pretrained model layers.
- Applying data augmentation techniques.
- Comparing model performance across different breeds.
- Investigating misclassified images and class-level performance.

[GitHub Repository](https://github.com/AdamMack03/Breed-Classification)
