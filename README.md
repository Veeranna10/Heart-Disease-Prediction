# Heart Disease Prediction Using Machine Learning

This project explores binary heart-disease classification using the UCI-style Cleveland heart disease dataset. It compares several machine-learning algorithms and evaluates their predictions.

## Models included

- Logistic Regression
- Gaussian Naive Bayes
- Linear Support Vector Machine
- K-Nearest Neighbours
- Decision Tree
- Random Forest
- XGBoost
- Neural Network

## Dataset

The dataset contains 303 patient records and 13 input features. The target column indicates whether heart disease is present (1) or absent (0).

Before using the dataset for a serious analysis, validate the unusual ca=4 value because the feature description documents values from 0 to 3.

## Results

Using the saved notebook outputs and its current single train/test split:

| Model | Accuracy |
|---|---:|
| Logistic Regression | 88.52% |
| Random Forest | 88.52% |
| Linear SVM | 86.89% |
| Decision Tree | 86.89% |
| Neural Network | 86.89% |
| Naive Bayes | 80.33% |
| XGBoost | 80.33% |
| KNN | 72.13% |

These values are only a baseline. The notebook should be improved with cross-validation and metrics such as recall, precision, F1-score, ROC-AUC, and a confusion matrix before comparing models.

## Run locally

    python3 -m venv venv
    source venv/bin/activate
    pip install -r requirements.txt
    jupyter notebook

Open Heart_disease_prediction.ipynb and run all cells from top to bottom.

## Limitations and disclaimer

The current notebook uses a small dataset and a single train/test split. It is intended for learning and demonstration only. This model is not a medical diagnostic tool and must not be used to make clinical decisions.
