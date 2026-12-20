# Titanic Survival Prediction

Predicts whether a passenger survived the Titanic disaster from ticket, age, sex, and family information.

## Problem

Binary classification: `Survived` (0 = did not survive, 1 = survived). This is a first end-to-end supervised workflow: explore the data, clean it, engineer features, then compare models against simple baselines.

## Dataset

- Source: [Kaggle - Titanic: Machine Learning from Disaster](https://www.kaggle.com/c/titanic)
- 891 passengers, 38.4% survived (342 of 891)
- Features: `Pclass`, `Name`, `Sex`, `Age`, `SibSp`, `Parch`, `Ticket`, `Fare`, `Cabin`, `Embarked`
- `data/titanic.csv` is the raw file. `data/titanic_cleaned.csv` is created by notebook 02.

## Approach

| # | Notebook | What it does |
|---|----------|--------------|
| 1 | `01_eda.ipynb` | Overview, missing values, univariate and bivariate analysis, correlations, survival by sex, class, age, fare, and family size |
| 2 | `02_data_cleaning.ipynb` | Fills missing values (group median, mode), builds features (Title, FamilySize, IsAlone, AgeGroup, FareBin, HasCabin), encodes categories |
| 3 | `03_model_building.ipynb` | Train/test split, scaling, 7 classifiers, cross-validation, GridSearchCV, ROC curves |

Shared helper functions live in `utils.py`.

## Baselines

A model is only useful if it beats a simple rule.

| Baseline rule | Approx. accuracy (all 891 passengers) |
|---------------|---------------------------------------|
| Predict that nobody survived | 61.6% |
| Predict survival if the passenger is female | 78.7% |

The sex-only rule is already strong, so a model has to beat about 79% to show it learned more than that.

## Results

Held-out test set of 179 passengers.

| Model | Accuracy | Precision | Recall | F1 |
|-------|----------|-----------|--------|----|
| Logistic Regression | 0.8380 | 0.7941 | 0.7826 | 0.7883 |
| SVM | 0.8268 | 0.7969 | 0.7391 | 0.7669 |
| Random Forest | 0.8156 | 0.7812 | 0.7246 | 0.7519 |
| Gradient Boosting | 0.8156 | 0.8103 | 0.6812 | 0.7402 |
| Decision Tree | 0.7989 | 0.7797 | 0.6667 | 0.7188 |
| Naive Bayes | 0.7765 | 0.6883 | 0.7681 | 0.7260 |
| KNN | 0.7709 | 0.7500 | 0.6087 | 0.6720 |
| Random Forest (tuned) | 0.8045 | 0.7656 | 0.7101 | 0.7368 |

Best GridSearchCV parameters: `max_depth=10, min_samples_leaf=1, min_samples_split=10, n_estimators=200`

5-fold cross-validation (mean accuracy): Logistic Regression 0.8175, Gradient Boosting 0.8133, SVM 0.8104, Random Forest 0.8077

## Key Findings

- Logistic Regression performed best: 83.8% accuracy and 0.7883 F1.
- Sex is the strongest predictor: about 74% of women survived versus about 19% of men.
- Passenger class matters: 63% survival in 1st class versus 24% in 3rd.
- Survivors paid an average fare of $48.40 versus $22.12 for non-survivors.
- Children under 12 and small families (2-4 members) survived at higher rates.
- Engineered features such as Title and HasCabin improved model performance.

## Limitations

- The test set is small (179 passengers). One passenger is about 0.6 percentage points, so gaps of one or two points between models are within noise. Cross-validation scores are a steadier guide.
- Tuning did not help: the tuned Random Forest (0.8045) scored below the untuned one (0.8156).
- The best model beats the sex-only baseline by about 5 points, so most of the predictive signal comes from sex and class.
- This is a small historical dataset. Results do not carry over to other settings.

## How to Run

```bash
cd 01-supervised/titanic-survival
pip install -r requirements.txt
jupyter lab
```

Run the notebooks in order: `01_eda.ipynb`, then `02_data_cleaning.ipynb`, then `03_model_building.ipynb`.

## Credits

Based on a project from [tkarim45/Beginner-Data-Science-Projects](https://github.com/tkarim45/Beginner-Data-Science-Projects) (MIT License).
