# Diabetes Prediction System

**Author:** Md Tanjimul Islam

A machine learning project that predicts a diabetes indicator (0 = no diabetes, 1 = prediabetes or diabetes) from health and lifestyle survey answers.

> **Disclaimer:** This is a learning project only. It is NOT a medical diagnosis tool and it is not medical advice. The target is a self-reported survey answer, not a verified clinical diagnosis. Do not use it for medical decisions.

## Dataset

- **Name:** CDC Diabetes Health Indicators (BRFSS 2015)
- **Source:** UCI Machine Learning Repository, dataset 891 - https://archive.ics.uci.edu/dataset/891
- **File used:** `diabetes_binary_health_indicators_BRFSS2015 - diabetes_binary_health_indicators_BRFSS2015.csv` (the full binary file, stored in this repo)
- **Size:** 253,680 rows and 22 columns (21 predictors + 1 target)
- **Target:** `Diabetes_binary` (0 = no diabetes, 1 = prediabetes or diabetes)
- **Class balance:** 86.07% class 0 and 13.93% class 1 (imbalanced)
- **Missing values:** none
- **Duplicated rows:** 24,206 (about 9.5%), kept on purpose because different people can give the same survey answers

## What I did

1. Looked at the data (shape, types, missing values, duplicates, class balance).
2. Made charts for the EDA (target distribution, BMI, age, general health, high blood pressure, correlation heatmap).
3. Split the data 80/20 with stratification (`random_state=42`).
4. Scaled the numeric and ordinal columns with `StandardScaler` and left the 0/1 columns as they are. Everything is inside a scikit-learn Pipeline, so nothing from the test set leaks into training.
5. Trained three models with `class_weight` set to balanced: Logistic Regression, Linear SVM and Random Forest.
6. Compared the models using 3-fold cross-validation on the training set only, then evaluated once on the test set.
7. Checked recall and precision across Sex and Age groups.
8. Wrote a small prediction function that checks the inputs before predicting.

## Model comparison (test set)

| Model | Accuracy | Precision (1) | Recall (1) | F1 (1) | ROC-AUC | PR-AUC |
|---|---|---|---|---|---|---|
| Logistic Regression | 0.7316 | 0.3108 | 0.7608 | 0.4413 | 0.8196 | 0.3926 |
| Linear SVM | 0.7275 | 0.3083 | 0.7686 | 0.4400 | 0.8194 | 0.3936 |
| **Random Forest** | 0.7286 | 0.3098 | 0.7721 | 0.4422 | 0.8226 | 0.4142 |
| Baseline (always 0) | 0.8607 | 0.0000 | 0.0000 | 0.0000 | 0.5000 | 0.1393 |

Cross-validation results on the training set (used to pick the best model):

| Model | CV F1 | CV Recall | CV ROC-AUC |
|---|---|---|---|
| Logistic Regression | 0.4433 | 0.7656 | 0.8233 |
| Linear SVM | 0.4411 | 0.7712 | 0.8230 |
| **Random Forest** | 0.4449 | 0.7762 | 0.8270 |

**Selected model:** Random Forest, because it had the highest cross-validation ROC-AUC.

Confusion matrix of the Random Forest on the test set: TN = 31,506, FP = 12,161, FN = 1,611, TP = 5,458.

The always-0 baseline has higher accuracy (86.07%) but never finds a single diabetes case, so accuracy is a poor score for this data. I focused on recall and F1 for class 1.

## How to run

1. Open the notebook in Google Colab.
2. Run the cells from top to bottom.
3. The notebook loads the dataset automatically, so no upload is needed. It first looks for the CSV in the same folder as the notebook. If it is not there, it downloads it from this GitHub repository. No paths from my own computer are used.
4. Install the libraries from `requirements.txt` if you run it somewhere other than Colab:

```
pip install -r requirements.txt
```

## Limitations

- The data is self-reported 2015 survey data, so it may be outdated and may not represent everyone.
- The target mixes prediabetes and diabetes and is not a verified clinical diagnosis.
- Fairness: recall is very low for the youngest age group (18-24), and it differs a bit between Sex groups, so the model may be biased.
- Class weights make the predicted probabilities inflated and not well calibrated.
- There was no external clinical validation.

## Files

- `README.md` - this file
- `one_page_summary.md` - short summary of the project
- `requirements.txt` - libraries used
- the Colab notebook (`.ipynb`)
