# Daily Mood Analysis and Prediction

This project is developed for the **DSA 210 (Introduction to Data Science)** course. It analyzes how daily habits and academic factors affect mood and applies machine learning models to predict mood (**happy / neutral / sad**).

---

## Dataset

The dataset consists of **40 daily observations collected over March – April 2026**.
Each row represents one day and includes behavioral, academic, and environmental factors.

### Raw Features

- **date**: Observation date
- **mood**: Target variable (*happy / neutral / sad*)
- **sleep**: Sleep duration (hours)
- **social_media_time**: Time spent on social media (hours)
- **exercise**: Whether exercise was done (1 = yes, 0 = no)
- **study_hours**: Study duration (hours)
- **exam_day**: Whether there was an exam (1/0)
- **assignment_due**: Whether there was a deadline (1/0)
- **days_to_exam**: Days remaining to the nearest exam
- **days_to_assignment**: Days remaining to the nearest assignment
- **weather**: Weather condition (*sunny / cloudy / rainy*)

### Engineered Features

To enrich the dataset (per Milestone 2 feedback), five additional features are derived:

- **is_weekend**: 1 if the day is Saturday/Sunday
- **sleep_deficit**: Hours short of an 8-hour sleep target
- **academic_pressure**: exam_day + assignment_due
- **deadline_soon**: 1 if an exam is within 2 days or an assignment within 1 day
- **study_per_sleep**: study_hours / sleep, a rough overwork indicator

---

## Hypotheses Tested

- **H1:** Less sleep leads to worse mood
- **H2:** More social media usage leads to worse mood
- **H3:** Exercise improves mood
- **H4:** Approaching exams negatively affects mood
- **H5:** Approaching deadlines negatively affects mood
- **H6:** Study hours are related to mood

---

## Machine Learning Modeling

Three classification models predict mood. The pipeline addresses the Milestone 2 feedback:

1. **SMOTE** — the target is imbalanced (sad=17, neutral=13, happy=10); SMOTE oversampling is applied *inside* the cross-validation pipeline to prevent data leakage.
2. **Feature engineering** — 9 raw columns expanded to 14 features.
3. **Hyperparameter tuning** — each model is tuned with `GridSearchCV` (5-fold, macro-F1 scoring).
4. **Model comparison** — all models evaluated on the same held-out test set with accuracy and macro-F1.

### Models

- Decision Tree
- k-Nearest Neighbors
- Random Forest

### Evaluation

- Train/Test split (80/20, stratified)
- 5-fold stratified cross-validation
- Accuracy and macro-F1
- Confusion matrix and classification report

Results are stored in `model_results.csv` and `figures/`.

---

## Repository Structure

```
mood_data.csv             # dataset (40 days)
ml_modeling.ipynb         # full modeling pipeline
model_results.csv         # model comparison summary
figures/                  # confusion matrices, feature importance, comparison plot
Final_Report.docx         # final project report
requirements.txt          # Python dependencies
```

## How to Reproduce

```bash
pip install -r requirements.txt
jupyter notebook ml_modeling.ipynb   # Run all cells
```

---

## AI Assistance Disclosure

In accordance with the course academic integrity policy, AI assistance (Claude) was used to help structure the modeling pipeline, debug code, and draft the report. All analytical decisions, data, and final interpretations are the author's own.
