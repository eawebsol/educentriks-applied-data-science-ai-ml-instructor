# Educentriks – Applied Data Science, AI/ML & Generative AI
## Course Management – Instructor Reference

**Programme Duration:** 23 Days | 32 Hours  
**Target Audience:** Students, Freshers and Working Professionals  
**Delivery Mode:** Instructor-led, Practical Walkthrough and Code-along  
**Document Type:** Course Management Reference  
**Repository:** Private Instructor Repository

---

## 1. Programme Overview

This repository supports the delivery and management of the Educentriks Applied Data Science, AI/ML and Generative AI training programme.

The programme is designed to develop practical skills in data science, machine learning, deep learning, natural language processing and generative AI.

The training emphasises:
- Understanding business problems before selecting analytical techniques.
- Learning concepts through practical demonstrations.
- Applying algorithms and frameworks using Python.
- Interpreting model outputs in a business context.
- Building practical projects and developing deployment awareness.

The programme is designed for instructor-led classroom delivery, with students participating in guided exercises and code-along activities.

## 2. Approved Curriculum – Blueprint V2

**Blueprint V2 is the authoritative curriculum reference.**

The programme consists of five modules:

| Module | Days | Coverage |
|---|---:|---|
| Module 1 – Foundations | 1–3 | Data Science lifecycle, statistical foundations, A/B testing, ML pipeline and bias–variance |
| Module 2 – Traditional Machine Learning | 4–11 | Regression, classification, KNN, Naive Bayes, decision trees, ensemble methods, SVM, clustering, PCA, validation, feature engineering and forecasting |
| Module 3 – Deep Learning | 12–17 | Neural networks, PyTorch, regularisation, CNN, transfer learning, RNN, LSTM, attention and transformers |
| Module 4 – NLP and Generative AI | 18–21 | NLP, vectorisation, text classification, sentiment analysis, BERT, Hugging Face, LLMs and RAG |
| Module 5 – Capstone and MLOps | 22–23 | Capstone integration, Streamlit deployment, MLOps concepts, presentations and mock interviews |

**Curriculum control guidelines:**
- Follow the approved day-by-day sequence in Blueprint V2.
- Do not redistribute topics between days without explicit approval.
- Do not introduce a different curriculum or change the approved programme structure.
- Use the detailed blueprint when preparing individual daily training materials.

## 3. Training Delivery Standards

### 3.1 Session Duration

- Total programme duration: 32 hours.
- Total training days: 23.
- Most sessions are 1.5 hours.
- Selected sessions are 1 hour.

Refer to the approved curriculum for the duration of each individual session.

### 3.2 Recommended Session Approach

| Training Component | Approximate Allocation |
|---|---:|
| Concept explanation | 20% |
| Instructor walkthrough | 40% |
| Hands-on modification and practice | 20% |
| Business interpretation and discussion | 20% |

These allocations are a delivery guideline rather than a rigid timetable.

### 3.3 Teaching Principles

1. Explain concepts clearly before introducing implementation.
2. Use practical business scenarios wherever appropriate.
3. Demonstrate code step by step.
4. Encourage students to modify and experiment with examples.
5. Discuss model outputs and their business implications.
6. Address common implementation mistakes and limitations.

Python programming, SQL, Excel, Power BI, Tableau and basic EDA have already been covered in the broader learning journey. Avoid unnecessarily repeating these subjects.

## 4. Technology and Development Environment

The programme prioritises free and open-source technologies wherever possible.

### 4.1 Standard Environment

| Component | Approved Standard |
|---|---|
| Python | Python 3.13.x – 64-bit |
| IDE | Visual Studio Code |
| Interactive Development | Jupyter Notebook |
| Virtual Environment | `.venv` |
| Package Installation | `python -m pip` |
| Dependency File | `requirements-py313.txt` |
| Version Control | Git and GitHub |
| Cloud Notebook Environment | Google Colab, where appropriate |

### 4.2 Core Libraries and Frameworks

| Area | Technology |
|---|---|
| Numerical Computing | NumPy |
| Data Manipulation | pandas |
| Data Visualisation | Matplotlib, Seaborn |
| Traditional Machine Learning | scikit-learn |
| Deep Learning | PyTorch |
| NLP and Language Models | Hugging Face ecosystem |
| Text Embeddings | Sentence Transformers |
| Application Deployment | Streamlit |

### 4.3 Environment Rules

- Use `.venv` as the standard local virtual environment name.
- Use `python -m pip` for package installation.
- Use `requirements-py313.txt` as the programme dependency reference.
- Do not substitute `uv` for the approved installation approach.
- PyTorch is the primary deep learning framework.
- TensorFlow/Keras may be discussed conceptually where useful, but should not replace the approved PyTorch focus.
- Do not assume students have NVIDIA GPUs.
- Use Google Colab for selected computationally intensive activities.
- Do not make paid APIs mandatory for classroom exercises.

## 5. Approved Dataset Journey

The programme follows a connected dataset journey to help students understand how analytical techniques are applied across different business and technical problems.

| Dataset | Primary Training Application |
|---|---|
| Synthetic Retail Dataset | Day 1 – Data Science foundations |
| Synthetic A/B Testing Dataset | Day 2 – Experimental design and A/B testing |
| T-ECD Retail | Behavioural analytics, feature engineering, clustering and recommendation foundations |
| TabReD Delivery ETA | Regression, model comparison and validation |
| NYC TLC | Temporal analysis and forecasting fundamentals |
| Fashion-MNIST | CNN and image classification |
| Bitext Customer Support | NLP and intent classification |
| Financial News Sentiment | Sentiment analysis |
| SQuAD | Question answering and transformers |
| Fictional Enterprise Documents | Retrieval-Augmented Generation (RAG) |

### Dataset Management Guidelines

- Verify dataset structure, column names and field meanings before preparing training materials.
- Do not assume column definitions or analytical findings without checking the source data.
- Provide dataset source links and download instructions where applicable.
- Respect the original dataset licences and usage restrictions.
- The T-ECD Retail classroom subset is approximately 172.81 MiB and uses 14 consecutive event partitions.
- T-ECD Retail is licensed under CC BY-NC-SA 4.0.
- Do not commit large datasets or model weights to GitHub.
- The repository's code licence, if any, does not automatically apply to third-party datasets.

## 6. Repository Organisation

The programme maintains two separate GitHub repositories.

### 6.1 Student Repository

**Repository:** [educentriks-applied-data-science-ai-ml](https://github.com/eawebsol/educentriks-applied-data-science-ai-ml)

The student repository contains learning materials intended for classroom participants, including:
- Learning guides and training notes.
- Practical notebooks.
- Exercises and assignments.
- Knowledge checks.
- Capstone project materials.
- Reference documents and troubleshooting guidance.

### 6.2 Instructor Repository

**Repository:** [educentriks-applied-data-science-ai-ml-instructor](https://github.com/eawebsol/educentriks-applied-data-science-ai-ml-instructor)

The instructor repository is private and contains trainer-only resources.

| Folder | Responsibility |
|---|---|
| `00_Course_Management/` | Programme-level management and reference documents |
| `01_Trainer_Guides/` | Daily instructor guides and delivery instructions |
| `02_Completed_Notebooks/` | Instructor-completed notebooks |
| `03_Exercise_Solutions/` | Exercise solutions and worked examples |
| `04_Assessment_Answer_Keys/` | Assessment answers and evaluation references |
| `05_Case_Studies/` | Instructor case studies and supporting material |
| `06_Datasets_and_Data_Dictionaries/` | Dataset references, dictionaries and supporting information |
| `07_Classroom_Delivery/` | Classroom delivery resources and supporting material |
| `08_Capstone_Evaluation/` | Capstone assessment and evaluation resources |
| `assets/` | Shared supporting assets |

### 6.3 Repository Separation

- Student-facing materials belong in the student repository.
- Trainer guides, completed notebooks, solutions and answer keys belong in the private instructor repository.
- Do not expose instructor-only solutions or assessment answers through the student repository.
- Keep corresponding student and instructor materials aligned.
- Follow the existing repository structure rather than creating unnecessary parallel folders.

## 7. Daily Training Material Development Workflow

Daily materials should be developed and reviewed systematically.

Recommended workflow:

1. Refer to the approved Blueprint V2.
2. Review the corresponding student-facing learning guide or README.
3. Prepare detailed student training notes.
4. Prepare practical notebooks and supporting exercises.
5. Prepare the corresponding instructor guide.
6. Complete the instructor notebook and exercise solutions.
7. Prepare assessment answer keys where required.
8. Review technical accuracy and consistency between student and instructor materials.
9. Submit the content for review before proceeding to the next file.

**Working principle:** Develop and review one file at a time. Avoid bulk generation of daily materials.

## 8. Quality and Documentation Standards

All training materials should follow these standards:

- Use clear, professional and consistent formatting.
- Explain technical concepts in an approachable manner.
- Use reproducible code examples.
- Include meaningful comments in instructional code.
- Use business-oriented examples wherever appropriate.
- Explain common errors, limitations and best practices.
- Ensure code is compatible with the approved Python environment.
- Verify dataset fields and outputs before publishing examples.
- Keep student and instructor materials consistent.
- Avoid unnecessary repetition of topics already covered.

## 9. Instructor Repository Confidentiality

This repository is intended for instructor use.

The following materials must remain within the private instructor repository:

- Instructor-only teaching notes.
- Completed notebooks.
- Exercise solutions.
- Assessment answer keys.
- Internal evaluation guidance.
- Trainer preparation and delivery references.

Check repository visibility and access permissions before adding or sharing instructor materials.

## 10. Programme Progress and Maintenance

This README serves as the central course management reference.

As the programme develops:
- Keep the approved curriculum reference unchanged unless formally revised.
- Maintain consistency in technical standards.
- Update supporting documentation when an approved programme-level decision changes.
- Keep dataset references and licensing information accurate.
- Maintain alignment between the student and instructor repositories.

**Current Development Status:** Day 1 – Data Science Foundations.

---

**End of Course Management Reference**

*Educentriks – Applied Data Science, AI/ML & Generative AI*  
*Private Instructor Repository – Internal Training Documentation*
