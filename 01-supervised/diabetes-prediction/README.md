# Diabetes Prediction

Predicts whether a patient has diabetes from eight diagnostic measurements in the Pima Indians Diabetes dataset.

## Problem

Binary classification: given 8 medical predictors, predict `Outcome` (0 = no diabetes, 1 = diabetes) for female patients of Pima Indian heritage, aged 21 or older.

## Dataset

- Source: [Pima Indians Diabetes Database (Kaggle)](https://www.kaggle.com/datasets/uciml/pima-indians-diabetes-database)
- 768 patients, 8 numeric predictors and 1 binary target
- 34.9% of patients are diabetic (class imbalance)
- `data/diabetes.csv` is the raw file. `data/diabetes_cleaned.csv` is created by notebook 02.

| Feature | Description |
|---------|-------------|
| Pregnancies | Number of pregnancies |
| Glucose | Plasma glucose concentration (2h oral glucose tolerance test) |
| BloodPressure | Diastolic blood pressure (mm Hg) |
| SkinThickness | Triceps skin fold thickness (mm) |
| Insulin | 2-hour serum insulin (mu U/ml) |
| BMI | Body mass index (weight in kg / height in m^2) |
| DiabetesPedigreeFunction | Genetic influence score |
| Age | Age in years |
| Outcome | 0 = no diabetes, 1 = diabetes |

## Approach

| # | Notebook | What it does |
|---|----------|--------------|
| 1 | `01_eda.ipynb` | Exploratory data analysis |
| 2 | `02_data_cleaning.ipynb` | Handles invalid zero values and engineers features |
| 3 | `03_model_building.ipynb` | Trains and compares 7 classifiers, then tunes the best with GridSearchCV |

Shared helper functions live in `utils.py`.

## Baseline

Predicting that nobody has diabetes is right about 65.1% of the time (100% minus the 34.9% diabetic rate), so a useful model must clearly beat 65%.

## Results

Held-out test set of 154 patients.

| Model | Accuracy | Precision | Recall | F1 |
|-------|----------|-----------|--------|----|
| KNN | 0.7792 | 0.6923 | 0.6667 | 0.6792 |
| Random Forest | 0.7727 | 0.7021 | 0.6111 | 0.6535 |
| SVM | 0.7532 | 0.6481 | 0.6481 | 0.6481 |
| Gradient Boosting | 0.7532 | 0.6667 | 0.5926 | 0.6275 |
| Logistic Regression | 0.7468 | 0.6596 | 0.5741 | 0.6139 |
| Decision Tree | 0.7403 | 0.6061 | 0.7407 | 0.6667 |
| Naive Bayes | 0.7013 | 0.5606 | 0.6852 | 0.6167 |
| Random Forest (tuned) | 0.7662 | 0.6957 | 0.5926 | 0.6400 |

Best GridSearchCV parameters: `max_depth=7, min_samples_leaf=2, min_samples_split=10, n_estimators=50`

## Key Findings

- Glucose is the strongest predictor (0.467 correlation). Patients with glucose above 126 had a 59.3% diabetes rate versus 8.1% for normal levels.
- BMI (0.293) and Age (0.238) are the next strongest.
- Insulin (48.7%) and SkinThickness (29.6%) had the most invalid zero values, which needed imputation.
- KNN had the highest F1 (0.6792), Random Forest the best accuracy (0.7727), and Decision Tree the best recall (0.7407), meaning the fewest missed diabetic patients.

## Limitations

- The test set is small (154 patients). One patient is about 0.65 percentage points, so the gaps between the top models are within noise.
- Tuning did not help: the tuned Random Forest (0.7662) scored below the untuned one (0.7727).
- Best accuracy is about 78%, roughly 13 points above the 65% baseline. Recall is only 0.59 to 0.74, so many diabetic patients are missed.
- The data covers one population (Pima Indian women aged 21 or older) and should not be applied to others.
- This is a learning project, not a medical tool.

## How to Run

```bash
cd 01-supervised/diabetes-prediction
pip install -r requirements.txt
jupyter lab
```

Run the notebooks in order: `01_eda.ipynb`, then `02_data_cleaning.ipynb`, then `03_model_building.ipynb`.

## Credits

Based on a project from [tkarim45/Beginner-Data-Science-Projects](https://github.com/tkarim45/Beginner-Data-Science-Projects) (MIT License).
