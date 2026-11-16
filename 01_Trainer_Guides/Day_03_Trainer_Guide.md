# Day 3: ML Pipeline and Bias–Variance
## Instructor Guide

**Programme:** Applied Data Science, AI/ML & Generative AI  
**Module:** 1 – Foundations  
**Duration:** 1.5 Hours (90 Minutes)  
**Audience:** Students, freshers and working professionals  
**Delivery:** Instructor-led, practical walkthrough and guided hands-on activity

---

## 1. Session Purpose

The purpose of this session is to introduce students to the basic workflow followed when developing a machine-learning model.

Students should understand that building a machine-learning model involves more than selecting an algorithm and running code. A reliable workflow requires appropriate feature and target selection, separation of training and testing data, model evaluation and checks for data leakage.

The session introduces overfitting, underfitting, bias and variance at a conceptual level. Students should leave understanding why a model's performance on training data does not necessarily indicate how well it will perform on new, unseen data.

**Instructor emphasis:** Focus on the reliability of the machine-learning process. Do not turn this session into a detailed lesson on regression algorithms, classification algorithms or hyperparameter optimisation. Those topics belong to later sessions in the approved curriculum.

## 2. Learning Objectives

By the end of the session, students should be able to:

1. Explain the stages of a basic machine-learning workflow.
2. Differentiate features, target, training data and testing data.
3. Explain overfitting, underfitting, bias and variance.
4. Recognise data leakage and explain why evaluation on unseen data matters.

## 3. Session Delivery Plan

| Session component | Duration | Instructor focus |
|---|---:|---|
| Conceptual foundation | 18 minutes | ML workflow, features, target and train/test split |
| Instructor walkthrough | 36 minutes | Build and run a basic scikit-learn workflow |
| Hands-on modification | 18 minutes | Modify the workflow and compare model performance |
| Business interpretation and recap | 18 minutes | Generalisation, model reliability and knowledge check |
| **Total** | **90 minutes** | |

Maintain a practical pace. Students should spend more time understanding and interpreting the workflow than typing lengthy code.

## 4. Topics to Cover

### 4.1 Machine-Learning Workflow

Introduce the basic stages:

1. Define the business problem.
2. Prepare and understand the dataset.
3. Identify features and target.
4. Split the data into training and testing sets.
5. Train a baseline model.
6. Evaluate model performance.
7. Interpret the results and limitations.

Explain that this is a simplified introductory workflow. Real production projects may involve additional steps such as validation, feature engineering, monitoring and deployment.

### 4.2 Features and Target

Explain the distinction using the delivery ETA scenario.

- **Features:** Information supplied to the model to make a prediction.
- **Target:** The value the model is expected to predict.

Ask students to identify possible input variables and the prediction target in a delivery-time problem.

Do not assume undocumented TabReD column meanings. Use only verified dataset documentation when naming actual features.

### 4.3 Training and Testing Data

Explain why the available dataset is separated into different portions.

- Training data is used to fit the model.
- Testing data is held back to evaluate performance on unseen observations.
- Testing data should not be used to train or repeatedly tune the model.

Emphasise that the purpose of testing is to estimate how well the model may generalise beyond the data it has already seen.

### 4.4 Overfitting and Underfitting

Use a simple business explanation:

- **Overfitting:** The model learns the training data too closely, including patterns that may not hold for new observations.
- **Underfitting:** The model is too simple or insufficiently trained to capture important patterns.
- **Generalisation:** The ability to perform reasonably well on data that was not used to train the model.

Introduce bias and variance conceptually. Avoid lengthy mathematical derivations.

### 4.5 Data Leakage

Explain that leakage occurs when information unavailable at prediction time, or information derived improperly from evaluation data, influences model training.

Discuss why leakage can produce misleadingly good evaluation results.

Use a delivery example: a model intended to estimate delivery time before dispatch must not rely on information that becomes available only after delivery.

## 5. Instructor Preparation

Before the session:

- Review the approved Day 3 student training notes.
- Verify Python 3.13 and the project `.venv` environment.
- Confirm that pandas and scikit-learn are installed.
- Open and test the demonstration notebook before class.
- Verify the actual TabReD dataset files, feature arrays, target definition and available documentation before using dataset-specific loading code.
- Confirm the metric and its interpretation against the target scale.
- Prepare a simple explanation of training versus testing performance.
- Ensure students can access the approved practice materials.

**Important dataset caution:** TabReD Delivery ETA is an approved regression dataset, and its available metadata confirms regression as the task type and RMSE as the evaluation metric. Do not describe the target as minutes or assign meanings to individual features unless the dataset documentation confirms them. Do not replace the dataset's supplied partitions with an arbitrary split without first checking the intended dataset protocol.

## 6. Instructor Walkthrough

**Activity: Build a Basic Machine-Learning Workflow**

Guide students through the following sequence:

1. Load and inspect the prepared dataset.
2. Identify the feature matrix and target variable.
3. Separate training and testing data using an appropriate method.
4. Create a basic scikit-learn workflow.
5. Train a baseline regression model.
6. Generate predictions for the test data.
7. Calculate and interpret RMSE.
8. Compare training and testing performance where appropriate.

Explain the purpose of each step before executing the code.

Where preprocessing is required, demonstrate the use of a scikit-learn `Pipeline` so that transformations are fitted on training data rather than allowing information from the test data to leak into training.

Do not introduce multiple algorithms or extensive parameter tuning in this session.

## 7. Case Study: Delivery ETA Prediction

**Business scenario**

A logistics company wants to estimate delivery times to improve customer communication and operational planning.

The initial model produces very good results on its training data. However, its predictions are less reliable when applied to new delivery records.

Ask students to consider:

- Why might training performance be better than testing performance?
- What happens if a model memorises historical patterns instead of learning general relationships?
- How could information from after the delivery event leak into the model?
- Why should the business evaluate a model before relying on its predictions?

**Expected business interpretation**

Students should recognise that a model must be evaluated on appropriate unseen data before its predictions are trusted for operational decisions.

An apparently accurate training result is not sufficient evidence of production readiness.

## 8. Hands-On Classroom Activity

**Assignment: Evaluate a Basic Machine-Learning Workflow**

Ask students to:

1. Identify the features and target.
2. Separate the training and testing data.
3. Train a baseline regression model.
4. Generate predictions on the test data.
5. Calculate the evaluation metric.
6. Compare training and testing performance where available.
7. Write a short interpretation of the model's behaviour.
8. Identify one possible source of data leakage.

**Expected Student Output**

Each student should produce:

- A working notebook with the basic workflow.
- Clearly identified features and target.
- A training/testing separation.
- Baseline model predictions.
- Evaluation results.
- A short explanation of whether the model appears to generalise.
- One example of potential data leakage.

The objective is not to produce the best possible prediction model. It is to demonstrate an understanding of a reliable evaluation workflow.

## 9. Common Student Difficulties

| Common difficulty | Instructor guidance |
|---|---|
| Confusing features and target | Ask what information enters the model and what value must be predicted. |
| Assuming training accuracy represents real-world performance | Explain that the model has already seen the training data. |
| Confusing overfitting with underfitting | Use the distinction between memorising training patterns and failing to learn useful patterns. |
| Treating RMSE as a percentage | Explain that RMSE is expressed in the same units as the target, or in the target's transformed scale. |
| Misunderstanding data leakage | Use the example of using post-delivery information to predict delivery time before dispatch. |
| Assuming a test score guarantees production performance | Explain that testing provides an estimate under the evaluation setup, not a guarantee. |

## 10. Assessment and Knowledge Check

Use these questions during the final recap.

**Q1. What is the difference between training and testing data?**

Expected answer: Training data is used to fit the model; testing data is held back to evaluate its performance on unseen observations.

**Q2. Why can a model perform well on training data but poorly on unseen data?**

Expected answer: It may have overfitted the training data and failed to generalise.

**Q3. What is the difference between bias and variance?**

Expected answer: Bias is error associated with overly simplistic assumptions; variance reflects sensitivity to changes in the training data.

**Q4. What is data leakage?**

Expected answer: It occurs when information that should not be available during model training or evaluation influences the model and produces misleading results.

**Q5. Why is generalisation important in a production environment?**

Expected answer: A deployed model must make useful predictions on new data, not just reproduce patterns from historical training records.

## 11. Session Closure and Next-Day Preparation

Conclude by reinforcing three points:

1. A machine-learning model must follow a structured workflow.
2. Training performance alone is not enough to establish model reliability.
3. Data leakage can make evaluation results misleading.

**Preview of Day 4:** Regression – introducing regression modelling and applying it to business prediction problems.

Before the next session, students should review the meaning of features, target, training data, testing data and RMSE.

---

**Instructor Reminder:** Keep this session focused on the machine-learning workflow and model reliability. Detailed regression algorithms and model optimisation should remain in their designated later sessions.
