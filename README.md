# Object Localization — Traditional ML vs Deep Learning

**Course:** Introduction to Machine Learning | Saint Louis University  
**Author:** Chris Eugene

---

## Overview

This project benchmarks five models — from classical regression to convolutional neural networks — on an **object localization** task: predicting the bounding box (x, y, width, height) of an object in a grayscale image.

---

## Models Compared

| Model | Category | MSE ↓ | IoU ↑ |
|-------|----------|--------|--------|
| Linear Regression | Traditional | 32.25 | 0.172 |
| K-Nearest Neighbors | Traditional | 9.38 | 0.517 |
| Decision Tree | Traditional | 39.10 | 0.282 |
| MLP (Multi-Layer Perceptron) | Deep Learning | 16.72 | 0.257 |
| **CNN** | **Deep Learning** | **1.13** | **0.584** |

> ✅ **Best model:** CNN with IoU of **0.584** and MSE of **1.13** — significantly outperforming all traditional approaches.

---

## Methodology

- Images loaded and paired with bounding box annotations from `image_annotation.csv`
- Features extracted per image; bounding boxes used as regression targets
- Evaluated using **Mean Squared Error (MSE)** and **Intersection over Union (IoU)**
- Visualised predictions vs ground truth boxes on both training and test sets

---

## Tech Stack

`Python` · `TensorFlow / Keras` · `scikit-learn` · `NumPy` · `Pandas` · `Matplotlib`

---

## Files

| File | Description |
|------|-------------|
| `Machine_learning_final_project.pdf` | Full Jupyter notebook (exported) with all code, outputs, and visualisations |
| `Object_Localization_Presentation.pptx` | Project presentation slides |

---

## Key Takeaway

CNNs capture spatial hierarchies in image data that tabular models fundamentally cannot — a **27× improvement in MSE** over KNN and a **3× improvement** in IoU vs the best traditional model.
