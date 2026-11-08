# Day 2 – Trainer Guide
## Experimental Design and A/B Testing

**Programme:** Educentriks – Applied Data Science, AI/ML & Generative AI  
**Module:** Module 1 – Foundations  
**Session Duration:** 90 Minutes  
**Level:** Beginner to Intermediate  
**Primary Tools:** Python 3.13, Jupyter Notebook, Faker, NumPy, Pandas and SciPy  
**Approved Dataset:** Synthetic A/B Testing Dataset

---

## 1. Session Purpose

The purpose of this session is to introduce students to controlled experimentation and demonstrate how organisations use A/B testing to evaluate business changes using statistical evidence.

Students should understand that business decisions should not be based solely on assumptions or observations. A controlled experiment provides a structured approach to comparing alternatives and evaluating whether an observed difference is statistically meaningful.

The session uses an e-commerce conversion scenario supported by a synthetic dataset generated using Faker, NumPy and Pandas.

The instructor should maintain a practical focus. Students are not expected to become statistical testing specialists in this session. They should understand the experimental process, interpret the results and explain what those results mean for a business decision.

## 2. Learning Outcomes

By the end of the session, students should be able to:

1. Explain the purpose of A/B testing and distinguish between control and treatment groups.
2. Understand random assignment, conversion rates and hypothesis formulation.
3. Generate and analyse a synthetic A/B testing dataset using Python.
4. Interpret a chi-square test result and explain the difference between statistical significance and business significance.

### Three Learning Levels

| Level | Expected competency |
|---|---|
| Understand | Explain experimental design, control groups, treatment groups and hypotheses. |
| Implement | Generate synthetic data, calculate conversion rates and perform a chi-square test. |
| Apply | Interpret experimental results and recommend an evidence-based business action. |

## 3. Instructor Preparation

Complete the following checks before the classroom session.

### 3.1 Environment Preparation

Confirm that the following are available:

- Python 3.13.x, 64-bit
- VS Code with Jupyter Notebook support
- Active `.venv` environment
- Faker
- NumPy
- Pandas
- SciPy

Install any missing dependencies using:

```bash
python -m pip install faker numpy pandas scipy
```

### 3.2 Materials to Keep Ready

- Approved Day 2 student training notes.
- Day 2 instructor notebook, once prepared and validated.
- Synthetic A/B testing dataset or the generator code.
- Projector and classroom demonstration environment.

### 3.3 Dataset Preparation

The approved dataset is generated during the session using Faker, NumPy and Pandas.

Dataset specifications:

| Attribute | Specification |
|---|---|
| Dataset name | Synthetic A/B Testing |
| Total visitors | 2,000 |
| Control group | 1,000 visitors |
| Treatment group | 1,000 visitors |
| Control conversion probability | 10% |
| Treatment conversion probability | 13% |
| Output file | `synthetic_ab_testing.csv` |

The dataset contains:

- `visitor_id`
- `visit_date`
- `device_type`
- `traffic_source`
- `experiment_group`
- `converted`
- `session_duration_sec`
- `pages_viewed`
- `order_value`

**Important instructor instruction:**

Use one generated dataset throughout the Day 2 learning activities. Do not generate separate datasets for individual demonstrations or exercises.

The random seed should remain fixed so that the classroom outputs are reproducible.

The conversion probabilities are deliberately controlled for teaching purposes. They are not estimates derived from real customer behaviour.

## 4. Session Delivery Plan – 90 Minutes

| Time | Duration | Teaching activity |
|---|---:|---|
| 00–18 min | 18 min | Concepts and experimental design |
| 18–54 min | 36 min | Instructor-led Python demonstration |
| 54–72 min | 18 min | Student hands-on activity |
| 72–90 min | 18 min | Business interpretation, knowledge check and recap |

### Phase 1 – Concepts and Experimental Design (18 Minutes)

**Objective:** Establish why businesses conduct controlled experiments.

Start with a familiar business scenario.

An e-commerce company wants to improve its checkout conversion rate. The product team proposes changing the checkout button from its existing design to a more prominent design.

Ask students:

- How would the company know whether the new design actually improves conversions?
- Would comparing this month's sales with last month's sales be sufficient?
- What other factors could influence the result?

Use the discussion to introduce controlled experimentation.

Explain the following concepts:

**A/B Testing**

A/B testing compares two versions of an experience to determine whether one performs better against a defined metric.

**Control Group (A)**

The group that experiences the existing version of the product or process.

**Treatment Group (B)**

The group that experiences the modified version.

**Random Assignment**

Visitors should be assigned to the groups using a random process to reduce systematic differences between the groups.

**Conversion Rate**

The proportion of visitors who complete the desired action.

\[
Conversion\ Rate =
\frac{Conversions}{Total\ Visitors}\times100
\]

**Hypothesis Formulation**

Introduce the two hypotheses:

- Null hypothesis (H₀): There is no difference in conversion rates between groups A and B.
- Alternative hypothesis (H₁): There is a difference in conversion rates between groups A and B.

Explain that the hypotheses are established before interpreting the experimental results.

**Teaching emphasis:** Students should understand that an A/B test is not simply a comparison of two sets of numbers. It is a controlled experiment designed to answer a specific business question.

### Phase 2 – Instructor-Led Python Demonstration (36 Minutes)

**Objective:** Demonstrate how an experiment can be represented, analysed and interpreted using Python.

Use the approved Day 2 instructor notebook when it is available.

Follow this sequence.

**Step 1 – Import Libraries**

Introduce the purpose of:

- Faker – generating realistic synthetic attributes.
- NumPy – random assignment and behavioural outcomes.
- Pandas – organising and analysing records.
- SciPy – performing statistical hypothesis testing.

Avoid spending time explaining basic Python syntax already covered in previous training.

**Step 2 – Generate the Dataset**

Demonstrate how the synthetic visitor dataset is created.

Explain:

- How visitors are assigned to groups.
- How conversion outcomes are generated.
- Why the two groups have different controlled conversion probabilities.
- Why a fixed random seed is important.

Generate 2,000 visitor records and export the resulting dataset as:

`synthetic_ab_testing.csv`

**Step 3 – Inspect the Dataset**

Display the first few records.

Ask students to identify:

- The visitor identifier.
- The experiment group.
- The conversion outcome.
- The device type.
- The traffic source.

Explain that one row represents one visitor in this experiment.

**Step 4 – Calculate Conversion Rates**

Use Pandas to calculate:

- Total visitors per group.
- Number of conversions per group.
- Conversion rate per group.

Expected output:

| Group | Visitors | Conversions | Conversion Rate |
|---|---:|---:|---:|
| A | 1,000 | 91 | 9.1% |
| B | 1,000 | 122 | 12.2% |

Ask students:

- Which group has the higher conversion rate?
- What is the absolute difference?
- Does this result alone prove that the new design is better?

Expected observations:

- Group B has a conversion rate of 12.2%.
- Group A has a conversion rate of 9.1%.
- The absolute uplift is 3.1 percentage points.
- The relative uplift is approximately 34.1%.

Emphasise that an observed difference does not automatically establish statistical significance.

**Step 5 – Perform the Chi-Square Test**

Introduce the chi-square test of independence as the statistical test used in this demonstration.

Explain that the test evaluates whether the observed association between experiment group and conversion outcome is statistically significant.

Use the contingency table:

| Group | Not Converted | Converted |
|---|---:|---:|
| A | 909 | 91 |
| B | 878 | 122 |

Expected test output:

| Statistic | Result |
|---|---:|
| Chi-square statistic | 4.7290 |
| p-value | 0.02966 |
| Degrees of freedom | 1 |
| Significance level (α) | 0.05 |

Decision:

Since the p-value is below 0.05, reject the null hypothesis at the 5% significance level.

**Important interpretation:**

The result provides statistical evidence of a difference in conversion outcomes between the two groups under the assumptions of the test.

Do not tell students that the p-value represents the probability that the null hypothesis is true.

### Phase 3 – Student Hands-On Activity (18 Minutes)

**Objective:** Allow students to modify and interpret the experiment.

Ask students to work with the generated dataset.

Assignment: Evaluate the A/B Testing Results.

Students should:

1. Load `synthetic_ab_testing.csv` using Pandas.
2. Display the total number of visitors in each group.
3. Calculate conversions and conversion rates.
4. Calculate the absolute difference in conversion rates.
5. Interpret the supplied chi-square test result.
6. Write a short business recommendation.

Expected student output:

A small analysis containing:

- Visitor count by group.
- Conversion count by group.
- Conversion rate by group.
- Difference in conversion rates.
- Statistical test decision.
- Business recommendation.

**Instructor guidance:**

Students may need help with Pandas grouping and aggregation. Guide them through the logic rather than immediately providing the complete solution.

The purpose of the activity is to develop analytical interpretation, not to test their ability to memorise Pandas syntax.

### Phase 4 – Business Interpretation and Recap (18 Minutes)

**Objective:** Connect statistical evidence to business decisions.

Return to the original e-commerce checkout scenario.

Ask students to explain what the results mean to a product manager.

Discuss the following:

- The treatment group achieved a higher observed conversion rate.
- The difference is statistically significant at the selected 5% significance level.
- The company should still consider the commercial value of the improvement.
- A statistically significant result does not automatically justify implementation.

Introduce the distinction:

**Statistical Significance**

Indicates whether the observed difference is sufficiently inconsistent with the null hypothesis under the statistical test assumptions.

**Business Significance**

Determines whether the observed improvement is commercially meaningful and worth implementing.

Discuss practical considerations:

- Additional revenue generated.
- Cost of implementing the change.
- Potential impact on customer experience.
- Whether the experiment was conducted correctly.
- Whether the result is likely to remain stable over time.

Conclude with a short knowledge check using the student training notes.

## 5. Statistical Concepts – Instructor Reference

The following concepts should be explained accurately and without unnecessary mathematical complexity.

### 5.1 Significance Level (Alpha)

The significance level is selected before conducting the hypothesis test.

For this session:

\[
\alpha = 0.05
\]

Explain that this represents the chosen threshold for controlling the probability of a Type I error under the null hypothesis.

### 5.2 P-Value

The p-value measures how unusual the observed result, or a more extreme result, would be if the null hypothesis and the test assumptions were true.

For the classroom experiment:

\[
p = 0.02966
\]

Since:

\[
0.02966 < 0.05
\]

The null hypothesis is rejected at the 5% significance level.

### 5.3 Chi-Square Test

The chi-square test compares observed frequencies with the frequencies expected under the null hypothesis.

For this session, the test is applied to a 2 × 2 contingency table.

The instructor should explain the purpose of the test and its interpretation rather than deriving the full mathematical formula.

### 5.4 Test Assumptions

Emphasise the following:

- Each visitor contributes one independent observation.
- The conversion outcome is categorical.
- Expected cell counts are sufficiently large.
- Visitors are assigned to groups using an appropriate randomisation process.

The classroom dataset satisfies the expected-count requirement. Its synthetic design also assumes independent visitor outcomes.

## 6. Common Student Difficulties

| Common difficulty | Instructor response |
|---|---|
| Confusing control and treatment groups | Return to the existing checkout design versus the modified design example. |
| Assuming a higher conversion rate proves success | Explain the need for statistical testing. |
| Confusing percentage points and percentage uplift | Use the 9.1% versus 12.2% example. |
| Believing a p-value is the probability that H₀ is true | Explain what the p-value measures under the null hypothesis. |
| Assuming statistical significance guarantees business value | Discuss implementation costs and commercial impact. |
| Confusing random assignment with random sampling | Explain that assignment determines group membership; sampling determines how observations enter a study. |

## 7. Instructor Cautions and Best Practices

1. Do not present synthetic data as real customer data.
2. Keep the random seed fixed to maintain reproducible results.
3. Do not change the approved conversion probabilities or dataset size during the demonstration.
4. Avoid introducing advanced statistical tests that are outside the session scope.
5. Do not interpret statistical significance as proof of causation without considering the experiment design.
6. Explain that a real experiment requires appropriate sample-size planning and monitoring.
7. Do not claim that a 34.1% relative uplift means revenue will automatically increase by 34.1%.
8. Ensure students distinguish statistical evidence from a business recommendation.

## 8. Session Assessment

Use the knowledge check provided in the student training notes.

Assess students on whether they can:

- Explain the roles of control and treatment groups.
- Define a conversion rate.
- State the null and alternative hypotheses.
- Interpret a p-value against a significance threshold.
- Explain why statistical significance and business significance are different.

Focus on conceptual understanding and the ability to communicate findings.

### Expected Competency by the End of the Session

A student should be able to explain the following business conclusion in their own words:

"The treatment group achieved a higher observed conversion rate than the control group. The chi-square test produced a p-value below the selected 5% significance level, providing statistical evidence of a difference in conversion outcomes. The business should evaluate the commercial impact and implementation considerations before adopting the change."

## 9. Session Closure and Next Day

Close the session by reinforcing that Data Science involves more than building predictive models. It also involves designing experiments, evaluating evidence and supporting better business decisions.

**Next Session: Day 3 – ML Pipeline and Bias–Variance**

Day 3 will build on the analytical foundations established in the first two sessions and introduce the machine learning workflow and the concepts of bias and variance.

---

**Instructor Repository:** This document is intended exclusively for trainer preparation and classroom delivery. Keep completed notebooks, exercise solutions and assessment answer keys in their designated folders within the private instructor repository.
