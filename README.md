# ML Projects

Hands-on machine learning projects organized by type of learning. Every project is a self-contained folder with its own README, requirements, notebooks, and source code.

## Map

| Folder | What it covers | Status |
|--------|----------------|--------|
| [01-supervised](01-supervised) | Learning from labeled examples: classification and regression | In progress |
| [02-unsupervised](02-unsupervised) | Finding structure without labels: clustering, anomaly detection, dimensionality reduction | Planned |
| [03-deep-learning](03-deep-learning) | Neural networks: CNNs, LSTMs, autoencoders | Planned |
| [04-reinforcement-learning](04-reinforcement-learning) | Agents that learn by trial and reward | Planned |

## Projects

| # | Project | Track | Key technique | Result |
|---|---------|-------|---------------|--------|
| 1 | [Titanic Survival](01-supervised/titanic-survival) | Supervised | 7 classifiers, GridSearchCV | 83.8% accuracy (Logistic Regression) vs 61.6% baseline |
| 2 | [Diabetes Prediction](01-supervised/diabetes-prediction) | Supervised | 7 classifiers, GridSearchCV | 77.9% accuracy (KNN) vs 65.1% baseline |
| 3 | [Customer Churn](01-supervised/customer-churn) | Supervised | Logistic regression from scratch | 88.9% accuracy vs 83.3% baseline |
| 4 | [Heart Failure Prediction](01-supervised/heart-failure) | Supervised | SVM, KNN, logistic regression | 84.4% accuracy (Logistic Regression) vs 66.7% baseline |
| 5 | [AirBnb Rental Prices](01-supervised/airbnb-rental-prices) | Supervised (regression) | Linear regression | R² 0.14 vs 0 baseline |

## Repo layout

```
ml-projects/
├── README.md
├── .gitignore
├── 01-supervised/
├── 02-unsupervised/
├── 03-deep-learning/
├── 04-reinforcement-learning/
├── shared/        <- helper code reused across projects
└── templates/     <- README template for new projects
```

## Project layout

Each project follows the same shape (see `templates/PROJECT_README_TEMPLATE.md`):

```
project-name/
├── README.md
├── requirements.txt
├── data/            <- raw/ and processed/ (large files are git-ignored)
├── notebooks/       <- 01-eda.ipynb, 02-model.ipynb, ...
├── src/             <- reusable code
└── reports/figures/ <- charts used in the README
```

## How to run a project

```bash
cd 01-supervised/project-name
pip install -r requirements.txt
jupyter lab
```

## Conventions

- Compare every model to a simple baseline and report the baseline in the README.
- Split time-ordered data by time, not randomly.
- Never commit API keys or passwords. Use a `.env` file (git-ignored).
- Do not commit large datasets. Link to the source instead.
- Number notebooks in the order they should be run.

## Credits

The Titanic, Diabetes, Customer Churn, Heart Failure, and AirBnb Rental Prices projects are based on [tkarim45/Beginner-Data-Science-Projects](https://github.com/tkarim45/Beginner-Data-Science-Projects) (MIT License).
