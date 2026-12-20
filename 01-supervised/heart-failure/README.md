# Heart Failure Prediction

Predicts whether a heart failure patient died during follow-up, using 12 clinical measurements and three classifiers.

## Problem

Binary classification: `DEATH_EVENT` (0 = survived the follow-up period, 1 = died). Cardiovascular disease is a leading cause of death worldwide, and a model that flags high-risk patients could help prioritize care.

This is a learning project, not a clinical tool.

## Dataset

- Source: [Heart Failure Clinical Records, UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/519/heart+failure+clinical+records) (Chicco and Jurman, 2020), licensed CC BY 4.0
- 299 patients, 96 deaths (32.1%) and 203 survivors
- Features: `age`, `anaemia`, `creatinine_phosphokinase`, `diabetes`, `ejection_fraction`, `high_blood_pressure`, `platelets`, `serum_creatinine`, `serum_sodium`, `sex`, `smoking`, `time`
- Target: `DEATH_EVENT`
- No missing values
- The file is named `heart_failure_clinical_records_dataset.csv.xls`, but it is a CSV file. The notebook reads it with `pd.read_csv`.

## Approach

All steps are in `heart_failure.ipynb`.

1. Check for missing values and look at the class balance, correlations, and outliers.
2. Standardize all features.
3. Split 70% train and 30% test (`random_state=25`), giving a test set of 90 patients (60 survivors and 30 deaths).
4. Train three models: a linear SVM, K-Nearest Neighbors (k=5), and logistic regression.
5. Compare accuracy, precision, recall, F1, confusion matrices, and classification reports.

## Baseline

Predicting that nobody dies is right about 67.9% of the time on all 299 patients (203 of 299), and 66.7% on the test set (60 of 90). A useful model must clearly beat about 67%.

## Results

Test set of 90 patients (30 deaths).

| Model | Accuracy | Precision | Recall | F1 |
|-------|----------|-----------|--------|----|
| Baseline: predict nobody dies | 66.7% | - | 0% | - |
| Linear SVM | 77.8% | 67.9% | 63.3% | 65.5% |
| K-Nearest Neighbors (k=5) | 72.2% | 61.9% | 43.3% | 51.0% |
| Logistic Regression | 84.4% | 76.7% | 76.7% | 76.7% |

Logistic regression confusion matrix (rows are the true class, columns are the prediction):

| | Predicted survived | Predicted died |
|---|---|---|
| Actually survived | 53 | 7 |
| Actually died | 7 | 23 |

Logistic regression caught 23 of the 30 deaths and raised 7 false alarms.

## Limitations

- The test set is small: 90 patients, 30 of them deaths. One patient is about 1.1 percentage points, so the gaps between models carry real uncertainty.
- The `time` column is the follow-up period in days. A patient who dies early has a short follow-up, so `time` is only known after the outcome and would not be available when predicting at the start. Using it likely makes the scores look better than they would in practice. A 2026 reanalysis of this dataset reports temporal leakage of this kind [Frontiers in Cardiovascular Medicine](https://www.frontiersin.org/journals/cardiovascular-medicine/articles/10.3389/fcvm.2026.1980349/full).
- The scaler is fitted on all 299 patients before the split, so the test set influences the scaling. This is a small effect, but it should be fitted on the training data only.
- None of the models are tuned, and there is no cross-validation. With 299 patients, results depend a lot on which patients land in the test set.
- The data comes from one hospital cohort, so results may not carry over to other populations.

## How to Run

```bash
cd 01-supervised/heart-failure
pip install -r requirements.txt
jupyter lab
```

Open `heart_failure.ipynb` and run all cells. Keep the data file in the same folder as the notebook.

## Credits

Based on a project from [tkarim45/Beginner-Data-Science-Projects](https://github.com/tkarim45/Beginner-Data-Science-Projects) (MIT License). Data: Chicco and Jurman (2020), UCI Machine Learning Repository, CC BY 4.0.
