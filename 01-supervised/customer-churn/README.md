# Customer Churn Prediction

Predicts which customers of a marketing agency are likely to churn (stop buying the service), using logistic regression written from scratch with NumPy.

## Problem

A marketing agency builds ads for client websites and loses a share of its clients each year. It wants to know which customers are most at risk so it can assign its account managers to them first. This is binary classification: `Churn` (0 = stayed, 1 = left).

## Dataset

- `customer_churn.csv`: 900 customers, 16.7% churned (150 of 900)
- `new_customers_1.csv`: new customers with no labels, used to demonstrate predictions
- Columns: `Names`, `Age`, `Total_Purchase`, `Account_Manager`, `Years`, `Num_Sites`, `Onboard_date`, `Location`, `Company`, `Churn`
- The model uses 5 numeric features: `Age`, `Total_Purchase`, `Account_Manager`, `Years`, and `Num_Sites`. It drops `Names`, `Location`, `Company`, and `Onboard_date`.

## Approach

All steps are in `customerChurn.ipynb`.

1. Drop the non-numeric columns.
2. Split 80% train and 20% test (`random_state=42`).
3. Standardize the features and add an intercept column.
4. Train with hand-written functions: sigmoid, cost function (log loss), and gradient descent (learning rate 0.01, 1000 iterations).
5. Predict churn when the predicted probability is above 0.5.
6. Predict churn risk for the customers in `new_customers_1.csv`.

## Baseline

Predicting that nobody churns is right about 83.3% of the time (100% minus the 16.7% churn rate). Because most customers stay, accuracy alone makes a weak model look good, so the baseline matters here.

## Results

| Model | Accuracy |
|-------|----------|
| Baseline: predict nobody churns | about 83.3% |
| Logistic regression from scratch | 88.9% |

The test set appears to hold 180 customers (88.9% is 160 of 180). The model is right on about 10 more customers than the baseline.

## Limitations

- Only accuracy is reported. Precision, recall, and a confusion matrix would show how many of the roughly 30 churners in the test set the model actually catches.
- With about 30 churners in the test set, the result is noisy. A single train/test split is not enough, and cross-validation would give a steadier estimate.
- The 0.5 probability cutoff is the default, not a tuned choice. An agency that wants to catch more at-risk customers would likely set it lower.
- The model uses 5 numeric columns. Location, company, and onboarding date were dropped without testing whether they help.
- It predicts who is at risk but not why they leave.

## How to Run

```bash
cd 01-supervised/customer-churn
pip install -r requirements.txt
jupyter lab
```

Open `customerChurn.ipynb` and run all cells. Keep the two CSV files in the same folder as the notebook.

## Credits

Based on a project from [tkarim45/Beginner-Data-Science-Projects](https://github.com/tkarim45/Beginner-Data-Science-Projects) (MIT License).
