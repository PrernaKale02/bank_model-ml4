# Binary Classification with a Bank Dataset (Kaggle)

This project builds a machine learning model to predict the probability of a binary target variable using a tabular banking dataset.

## Approach

- Label Encoding for categorical features
- LightGBM classifier
- Train/Validation split
- ROC-AUC metric

## How to Run

pip install -r requirements.txt  
python train.py

## Files

- train.py : training and inference script
- submission.csv : Kaggle submission file

## Result

Validation ROC-AUC ≈ 0.7+

Notebook used: bank_model.ipynb
Model: LightGBM
Metric: ROC-AUC
