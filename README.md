[README_Depression_Analysis.md](https://github.com/user-attachments/files/28397524/README_Depression_Analysis.md)
# 🧩 Mental Health & Depression Analysis — Intelligent Data & Text Analytics

![Python](https://img.shields.io/badge/Python-3.10+-blue?style=flat-square&logo=python)
![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-orange?style=flat-square&logo=scikit-learn)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen?style=flat-square)
![Type](https://img.shields.io/badge/Type-Classification%20%7C%20Regression%20%7C%20Clustering%20%7C%20Association%20Rules-purple?style=flat-square)

---

## Project Overview

This project analyses a workplace mental health dataset to identify factors that contribute to depression, build predictive models, and uncover hidden behavioural patterns. Four distinct analytical approaches are applied — classification, regression, clustering, and association rule mining — to provide a comprehensive view of the data.

> **Goal:** Predict depression outcomes and understand the interplay between work environment, financial stress, lifestyle, and mental health.

---

## Repository Structure

```
Mental-Health-Depression-Analysis/
│
├── data/                              # Raw and processed datasets
├── notebooks/
│   └── IDTA_CW2.ipynb                 # Full analysis notebook
├── README.md
```

---

## Dataset

- **Domain:** Workplace mental health and depression
- **Features:** Age, sleep duration, work pressure, job satisfaction, financial stress, and more (11 features total)
- **Target:** Depression status (binary classification) and age (regression)

---

## Analysis Breakdown

### Task 1 — Descriptive Analytics & EDA
- Summary statistics for all numerical and categorical features
- Correlation matrix identifying inter-variable relationships
- **Visualisations:**
  - Box plot: Age by depression status
  - Stacked bar chart: Sleep duration vs depression
  - Grouped bar chart: Depression rate by work pressure and job satisfaction
  - Scatter plot: Financial stress vs job satisfaction (coloured by depression rate)
  - Heatmap: Categorical variables vs depression rate

### Task 2 — Classification: Predicting Depression
- **Target:** Binary depression outcome
- Data preparation including encoding and scaling
- **Models compared:**
  | Model | Notes |
  |-------|-------|
  | Random Forest Classifier | Ensemble, handles non-linearity |
  | SVM Classifier | Effective in high-dimensional spaces |
  | Gradient Boosting *(optional)* | Boosted ensemble for improved accuracy |
- Full comparison of model accuracy, precision, recall, and F1-score

### Task 3 — Regression: Predicting Age
- **Target:** Continuous age attribute
- **Models compared:**
  | Model | Notes |
  |-------|-------|
  | Random Forest Regressor | Captures non-linear relationships |
  | Linear Regression | Baseline interpretable model |
- Evaluation using MAE, RMSE, and R²

### Task 4 — Association Rule Mining
- **Algorithm:** Apriori / FP-Growth
- Discovered rules linking lifestyle and workplace factors to depression
- Selected rules for business interpretation:
  - Rules #59, #276, #987, #992, #1295 highlighted for actionable insight
- Rules evaluated on support, confidence, and lift

### Task 5 — Clustering: Patient Segmentation
- **Feature selection:** Reduced to 8 most relevant mental health features to improve cluster clarity
- **Algorithms compared:**
  | Algorithm | Type | Notes |
  |-----------|------|-------|
  | K-Means | Partitional | Baseline clustering approach |
  | Agglomerative | Hierarchical (bottom-up) | Dendrogram-based grouping |
- Evaluated using Silhouette Score and Davies-Bouldin Index

---

## Tools & Libraries

| Category | Tools |
|---|---|
| Language | Python 3 |
| Data Manipulation | pandas, NumPy |
| Visualisation | Matplotlib, Seaborn |
| Machine Learning | scikit-learn |
| Association Mining | mlxtend |
| Environment | Google Colab |

---

## Key Findings

- **Work pressure, financial stress, and sleep duration** are among the strongest predictors of depression
- Association rules revealed that high financial stress combined with low job satisfaction is strongly linked to depression outcomes
- Agglomerative clustering produced more interpretable groupings compared to K-Means on this dataset
- Random Forest outperformed SVM on classification accuracy due to its ability to handle feature interactions

---

## How to Run

1. Clone the repository
2. Open `notebooks/IDTA_CW2.ipynb` in Google Colab or Jupyter
3. Upload/connect the dataset
4. Run all cells sequentially

---

## Author

**William C** | [@chijokow](https://github.com/chijokow)  
Data Analyst | Python · SQL · Power BI

---
