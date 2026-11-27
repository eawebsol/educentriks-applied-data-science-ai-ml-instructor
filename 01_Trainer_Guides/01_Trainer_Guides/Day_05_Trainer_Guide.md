# Day 5 – Classification: Trainer Guide

**Programme:** Applied Data Science, AI/ML & Generative AI  
**Module:** Traditional Machine Learning  
**Duration:** 1.5 Hours  
**Primary Tools:** Python 3.13, Jupyter Notebook, pandas, scikit-learn, Matplotlib and Seaborn  
**Dataset:** T-ECD Retail Classroom

---

## 1. Session Purpose

This session introduces students to classification, a supervised machine learning technique used to predict categorical outcomes.

Students will work with the approved T-ECD Retail Classroom dataset to build a classification workflow that predicts the recorded `action_type` using selected event attributes.

The emphasis is on understanding the classification workflow, evaluating model performance and interpreting results in a business context—not on building a production-ready predictive system.

## 2. Learning Outcomes

By the end of the session, students should be able to:

1. Explain classification and distinguish it from regression.
2. Prepare categorical and numerical features for a machine learning model.
3. Train and evaluate a classification model using scikit-learn.
4. Interpret accuracy, precision, recall, F1-score and a confusion matrix.

### Learning Levels

| Level | Expected capability |
|---|---|
| Understand | Explain classification, target variables, features and class imbalance |
| Implement | Prepare data, split it and train a classification model |
| Apply | Interpret evaluation metrics and communicate model limitations |

## 3. Instructor Preparation

Before the session:

- Confirm Python 3.13 and the course `.venv` environment are working.
- Confirm the required libraries are installed.
- Verify the T-ECD Retail Classroom dataset is available locally.
- Open and test `Day_05_Classification_Student_Practice.ipynb`.
- Ensure students can access the student repository.
- Review the dataset licence and attribution requirements.

Install any missing dependencies:

```powershell
python -m pip install pandas numpy pyarrow scikit-learn matplotlib seaborn
```

### Dataset Information

The approved classroom dataset contains event-level retail interaction records.

Documented fields:

| Field | Description |
|---|---|
| `timestamp` | Event timestamp |
| `user_id` | User identifier |
| `item_id` | Item identifier |
| `subdomain` | Retail subdomain |
| `action_type` | Recorded interaction type |
| `os` | Operating system |

The dataset contains 14 consecutive event partitions. The classroom subset is approximately 172.81 MiB.

**Important:** Do not describe the exercise as predicting future customer behaviour. The notebook predicts the recorded `action_type` from selected attributes of the same event record. This is an introductory classification exercise, not a validated future-event prediction system.

## 4. Session Delivery Plan

| Session segment | Duration | Instructor focus |
|---|---:|---|
| Conceptual foundation | 18 min | Classification, regression vs classification, features, target and class imbalance |
| Instructor walkthrough | 36 min | Dataset inspection, preprocessing, baseline and Logistic Regression |
| Hands-on modification | 18 min | Students modify model settings and compare results |
| Business interpretation and recap | 18 min | Evaluation metrics, confusion matrix, limitations and knowledge check |
| **Total** | **90 min** | |

## 5. Conceptual Teaching Guide

### A. Classification vs Regression

Explain the difference using business examples:

- Regression predicts a numerical value, such as delivery time or sales amount.
- Classification predicts a category, such as customer intent, transaction status or interaction type.

Connect this to Day 4: regression predicted a continuous target; today's session predicts a categorical target.

### B. Features and Target

For this exercise:

- Target: `action_type`
- Predictors: `subdomain`, `os`, event hour and event day of week.
- Raw `user_id` and `item_id` are excluded from the introductory model.

Explain why identifiers are not automatically useful predictive features.

### C. Class Imbalance

Students should inspect the distribution of the target before training.

Explain that a model can achieve apparently high accuracy by favouring a frequent class while performing poorly on less frequent classes.

Introduce macro and weighted F1-scores as complementary evaluation measures.

### D. Train/Test Split

Explain why the model must be evaluated on records that were not used to fit it.

The student notebook uses a stratified train/test split to preserve class proportions as far as possible.

### E. Classification Metrics

| Metric | Instructor explanation |
|---|---|
| Accuracy | Overall proportion of correct predictions |
| Precision | Of the records predicted as a class, how many were correct? |
| Recall | Of the actual records belonging to a class, how many were identified? |
| F1-score | Harmonic balance between precision and recall |
| Confusion matrix | Shows actual classes against predicted classes |

Emphasise that the correct metric depends on the business cost of different errors.

## 6. Instructor Walkthrough

Follow the student notebook in sequence.

1. Load the T-ECD Parquet partitions.
2. Inspect the dataset shape, columns and data types.
3. Validate the documented schema.
4. Examine the distribution of `action_type`.
5. Create a reproducible sample for classroom execution.
6. Derive event hour and day of week from `timestamp`.
7. Select the target and predictor columns.
8. Perform a stratified train/test split.
9. Build preprocessing using imputation, one-hot encoding and scaling.
10. Train a `DummyClassifier` baseline.
11. Train `LogisticRegression` with `class_weight="balanced"`.
12. Compare accuracy, macro precision, macro recall, macro F1 and weighted F1.
13. Review the classification report and confusion matrix.

### Models Used

**Baseline:** `DummyClassifier`

Purpose: establish a simple benchmark before evaluating a trained model.

**Classification model:** `LogisticRegression`

Purpose: demonstrate a practical multiclass classification workflow with preprocessing.

The balanced class-weight setting is an experiment to discuss, not a guarantee of improved performance.

## 7. Real-World Business Discussion

### Case Study: Retail Interaction Analytics

A retail business records customer interactions such as product views, cart activity and purchases.

An analytics team wants to understand whether event attributes can help distinguish recorded interaction categories.

Discuss:

- Why should the business inspect the distribution of interaction types?
- What happens if the model performs well on frequent categories but poorly on rare ones?
- Why is accuracy alone insufficient?
- What additional data would be needed to predict a customer's next action?
- What risks arise when model outputs are used to make business decisions?

**Instructor caution:** The classroom exercise identifies patterns in recorded event data. It does not establish customer intent, causality or future behaviour.

## 8. Hands-On Exercise

### Assignment: Evaluate a Retail Event Classification Model

Ask students to:

1. Inspect the target distribution.
2. Identify the most frequent and least frequent classes.
3. Train the baseline model.
4. Train the Logistic Regression model.
5. Compare their evaluation metrics.
6. Examine the confusion matrix.
7. Explain which classes are difficult to distinguish.
8. Write a short business interpretation of the results.

### Expected Output

Students should submit:

- A completed practice notebook.
- Target distribution visualisation.
- Baseline and trained-model metric comparison.
- Classification report.
- Confusion matrix.
- A short written interpretation and limitation statement.

### Suggested Challenge

Ask students to compare the model with and without `class_weight="balanced"`.

They should explain whether the change improves macro F1 and whether any improvement comes at the cost of accuracy or performance on other classes.

Do not prescribe a particular outcome; students should report the results they actually obtain.

## 9. Common Student Difficulties

| Difficulty | Instructor guidance |
|---|---|
| Confusing regression and classification | Revisit the type of target variable |
| Encoding errors | Explain why categorical values need encoding |
| Unexpected class imbalance | Inspect target counts before modelling |
| High accuracy but weak minority-class performance | Review per-class precision, recall and F1 |
| Confusion matrix interpretation | Explain actual labels versus predicted labels |
| Slow model execution | Use the reproducible classroom sample provided in the notebook |

## 10. Assessment and Knowledge Check

Ask students to answer:

1. What is the difference between regression and classification?
2. Why is stratified splitting useful for imbalanced classification?
3. What does precision measure?
4. Why can accuracy be misleading on an imbalanced dataset?
5. What information does a confusion matrix provide?

Use the answers to assess conceptual understanding rather than memorisation.

## 11. Instructor Validation Checklist

Before closing the session, confirm that students can:

- [ ] Identify the target and predictor variables.
- [ ] Explain why identifiers were excluded.
- [ ] Describe the purpose of a train/test split.
- [ ] Explain the baseline model.
- [ ] Interpret accuracy, precision, recall and F1-score.
- [ ] Read a confusion matrix.
- [ ] Explain at least one limitation of the exercise.

## 12. Session Closure and Next Session

Reinforce the central lesson:

Classification is not simply about achieving high accuracy. A useful model must be evaluated across classes, interpreted in context and assessed against the business consequences of its errors.

**Next session:** Continue with the approved Traditional Machine Learning curriculum sequence. Do not introduce additional algorithms in this session beyond the scope of the approved Day 5 notebook.
