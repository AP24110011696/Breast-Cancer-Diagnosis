# Breast Cancer Diagnosis: Decision Tree vs KNN

**Made by:** Namburu Sravya

## Overview
This project classifies breast tumours as benign (B) or malignant (M) and compares two models: a Decision Tree and K-Nearest Neighbours (KNN).

## Dataset
UCI Breast Cancer Wisconsin (Diagnostic), loaded with `ucimlrepo` (id 17).

- 569 samples and 30 numeric features
- 357 benign, 212 malignant
- No missing values or duplicate rows

## Steps
1. Explore the data (class counts, box plot, correlation heatmap).
2. Encode the target (B = 0, M = 1).
3. Split into 455 training and 114 testing samples (80/20, stratified, `random_state=42`).
4. Scale the features for KNN with `StandardScaler`.
5. Train a Decision Tree (Gini, `max_depth=4`) and KNN (`k=5`).
6. Evaluate with metrics, confusion matrices and a train/test comparison.

## Results (test set)
| Metric | Decision Tree | KNN |
|---|---|---|
| Accuracy | 91.23% | 95.61% |
| Precision | 94.44% | 97.44% |
| Recall | 80.95% | 90.48% |
| F1 score | 87.18% | 93.83% |
| Training accuracy | 98.24% | 97.80% |

KNN scored higher on all four test metrics. It also had a smaller gap between training and testing accuracy (2.19 points, against 7.01 for the Decision Tree).

## How to run
```bash
pip install ucimlrepo pandas numpy matplotlib seaborn scikit-learn jupyter
jupyter notebook ML_PROJECT_Updated.ipynb
```
Run the cells from top to bottom. An internet connection is needed to download the dataset.
