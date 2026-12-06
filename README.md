
# Credit Card Fraud Detection

## Project Overview

This project explores the use of Machine Learning to detect fraudulent credit card transactions.

The dataset is highly imbalanced, with legitimate transactions significantly outnumbering fraudulent ones. To address this issue, random undersampling was applied to balance the training dataset before training a Logistic Regression model.

The project also covers data preprocessing and model evaluation using a confusion matrix, recall, precision, and accuracy.

## Dataset

The dataset was obtained from Kaggle using KaggleHub:

```python
kagglehub.dataset_download("mlg-ulb/creditcardfraud")
```

**Original dataset:** https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud

All rights and ownership of the dataset remain with its original creators.

## Technologies

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- KaggleHub
- Joblib

## Disclaimer

This project was developed strictly for educational purposes as part of my Machine Learning learning journey. It is an independent educational project and is not intended for commercial use or real-world financial decision-making.
