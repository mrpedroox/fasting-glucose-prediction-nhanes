# Fasting Glucose Prediction — NHANES

> Predicting fasting plasma glucose (mg/dL) from non-invasive demographic and anthropometric variables using machine learning regression models.

---

## Overview

Can we estimate someone's fasting blood glucose **without a blood test** — using only easy-to-collect information like age, body measurements, and blood pressure?

This project tackles that question as a **regression problem**, predicting the exact glucose value in mg/dL rather than just classifying someone as diabetic or not. We use real-world public data from the **NHANES** survey (CDC/USA) and compare four machine learning models.

---

## Dataset

**Source:** [NHANES — National Health and Nutrition Examination Survey](https://www.cdc.gov/nchs/nhanes/) (CDC/USA)

**Cycles used:** 2015–2016, 2017–2018, and 2021–2023

**Final sample:** 7,612 participants after cleaning

| Category | Variables |
|---|---|
| Demographics | Age, sex, race/ethnicity, income-to-poverty ratio |
| Body measurements | BMI, waist circumference, weight, height |
| Blood pressure | Systolic and diastolic (1st reading) |
| Target | Fasting plasma glucose (mg/dL) |

**Clinical thresholds (ADA):**
- < 100 mg/dL → Normal
- 100–125 mg/dL → Pre-diabetes
- ≥ 126 mg/dL → Diabetes

---

## Models

| Model | Description |
|---|---|
| Linear Regression | Baseline model |
| Ridge (α=1) | L2-regularized linear regression — handles multicollinearity between BMI, waist, and weight |
| Random Forest | 300 decision trees — tests for non-linear patterns |
| Gradient Boosting | Sequential trees with Grid Search hyperparameter tuning |

---

## Results

| Model | MAE (mg/dL) | RMSE (mg/dL) | R² (test) | R² (CV) |
|---|---|---|---|---|
| Ridge | 15.90 | 29.13 | 0.139 | 0.117 ± 0.010 |
| Linear Regression | 15.90 | 29.13 | 0.139 | 0.117 ± 0.010 |
| Gradient Boosting | 15.62 | 29.30 | 0.128 | 0.121 ± 0.013 |
| Random Forest | 16.85 | 30.30 | 0.068 | 0.063 ± 0.011 |

**Key findings:**
- Linear Regression ties with optimized Gradient Boosting — the relationship between these variables and glucose is essentially linear
- R² ≈ 0.13 is not an implementation error — it reflects the inherent difficulty of predicting exact glucose without a blood test
- Waist circumference and age are the strongest predictors, consistent with the literature

---

## Robustness Tests

**Test 1 — Blood pressure measurement method:**
NHANES changed its BP measurement protocol across cycles (auscultatory → oscillometric). We built three scenarios to test whether this affects results. It does not — rankings and performance are consistent across all three.

**Test 2 — Outlier removal:**
Removing high glucose values (diabetic patients) from training data seems to improve MAE superficially, but R² drops from 0.14 to 0.04 and RMSE worsens by ~10 mg/dL on diabetic patients specifically. These values are real clinical signal, not noise.

---

## Project Structure

```
fasting-glucose-prediction-nhanes/
│
├── main.ipynb              # Main notebook: data download, cleaning, training, evaluation
├── paper.pdf               # Full project report (Portuguese)
├── README.md
```

---

## How to Run

1. Clone the repository:
```bash
git clone https://github.com/mrpedroox/fasting-glucose-prediction-nhanes.git
cd fasting-glucose-prediction-nhanes
```

2. Install dependencies:
```bash
pip install pandas numpy scikit-learn matplotlib seaborn requests
```

3. Run the notebook:
```bash
jupyter notebook main.ipynb
```

> The notebook downloads NHANES data directly from the CDC server — no manual download needed.

---

## Limitations

- NHANES is a US-based sample; results may not generalize to other populations
- Survey sampling weights were not applied (predictive modeling focus)
- Key variables such as diet, physical activity, medication use, and HbA1c were not included

---

## Future Work

- Reframe as a multi-class classification problem (normal / pre-diabetes / diabetes)
- Include diet and HbA1c variables and measure the gain
- Test additional models: XGBoost, SVR, neural networks
- Apply NHANES sampling weights for population-level inference

---

## Authors

| Name | Contribution |
|---|---|
| Misael Lemos Monteiro | Data collection, NHANES pipeline, scenario design, missing value handling |
| Pedro Henrique Teixeira Tavares | Feature engineering, exploratory data analysis, model training and comparison |
| Levi Félix Barbosa | Robustness experiments, model persistence, paper writing |

---

## References

- CDC. *National Diabetes Statistics Report*, 2024.
- American Diabetes Association. *Standards of Care in Diabetes — 2023*. Diabetes Care, 46(Suppl. 1).
- Riveros Perez & Avella-Molano. *BMJ Open*, 15(3), e096595, 2025.
- Owess et al. *Int. J. Environ. Res. Public Health*, 21(7), 840, 2024.

---

## Course

Final project for the **Machine Learning** course (2026.1)
Prof. César Lincoln Cavalcante Mattos — Universidade Federal do Ceará (UFC)
