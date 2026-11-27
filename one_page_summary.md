# Diabetes Prediction System: One-Page Summary

**Author:** Md Tanjimul Islam

**Problem:** Can a model predict whether a person reports prediabetes or diabetes using only health and lifestyle survey answers? This is a learning project, not a diagnosis tool.

**Dataset:** CDC Diabetes Health Indicators (BRFSS 2015), UCI dataset 891. It has 253,680 respondents, 21 predictors and one target (`Diabetes_binary`). There are no missing values. Only 13.93% of respondents are in class 1, so the data is imbalanced. There are 24,206 duplicated rows, which I kept because different people can give the same answers.

**Preprocessing:** 80/20 stratified train/test split. Numeric and ordinal columns (BMI, MentHlth, PhysHlth, GenHlth, Age, Education, Income) were scaled with StandardScaler. The 14 binary columns were left as 0/1. Everything is inside a Pipeline so the test set never leaks into training.

**Models:** Logistic Regression, Linear SVM and Random Forest, all with balanced class weights. I compared them with 3-fold cross-validation on the training set only.

**Best model:** Random Forest (highest CV ROC-AUC of 0.8270). Results on the untouched test set:

| Accuracy | Precision (1) | Recall (1) | F1 (1) | ROC-AUC | PR-AUC |
|---|---|---|---|---|---|
| 0.7286 | 0.3098 | 0.7721 | 0.4422 | 0.8226 | 0.4142 |

It found about 77% of the diabetes cases (5,458 of 7,069), but only about 31% of the people it flagged actually had the indicator. The "always 0" baseline gets 86.07% accuracy but finds zero cases, so recall and F1 matter more than accuracy here.

**Three findings (associations, not causes):**
1. The diabetes rate rises with age, from 1.4% in the 18-24 group to about 21-22% in the 65-79 groups.
2. People rating their general health as "poor" had a 37.9% diabetes rate, compared with 2.5% for "excellent".
3. People with high blood pressure had a 24.4% diabetes rate, compared with 6.0% for those without it.

**One limitation:** The data is self-reported 2015 survey data and the model is weak for some groups. For example, recall for ages 18-24 is only 0.071, while it is 0.78 or higher for ages 55 and older. The model should not be used for any medical decision.
