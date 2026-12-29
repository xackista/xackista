# End-to-End Machine Learning: Customer Churn Prediction

**Status: In Progress**

## Overview

This project is an applied machine-learning exercise focused on predicting customer churn from a public dataset. The aim is to build a clear, reproducible workflow and understand the decisions involved at each stage—not just produce a model score.

## Work areas

- Inspect the dataset, identify data-quality issues and explore feature distributions.
- Prepare features and define leakage-safe training and evaluation splits.
- Establish a simple baseline before comparing candidate models.
- Evaluate precision, recall, F1-score, ROC-AUC and the confusion matrix.
- Review false positives and false negatives, and document model limitations.
- Keep preprocessing and inference steps reproducible.

## Technical stack

Python, pandas, NumPy, scikit-learn, Matplotlib and Jupyter.

## Working structure

```text
ai-ml-foundations/
├── data/                 # Dataset instructions; do not commit private data
├── notebooks/
├── src/
│   ├── preprocessing.py
│   ├── train.py
│   └── predict.py
├── tests/
├── requirements.txt
└── README.md
```

## Validation checklist

- [ ] Record the public dataset source and target definition.
- [ ] Complete exploratory analysis and data-quality checks.
- [ ] Build and document a baseline model.
- [ ] Compare models using appropriate metrics.
- [ ] Review errors and potential data leakage.
- [ ] Add reproducible setup and execution instructions.

## Notes

This is an active learning project. Dataset-specific findings, model metrics and conclusions will be recorded here after they have been generated and checked. No performance results are claimed in advance.
