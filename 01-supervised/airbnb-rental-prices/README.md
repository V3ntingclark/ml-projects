# AirBnb Rental Prices

Predicts the nightly price of a New York City Airbnb listing from its location, room type, and booking rules, using linear regression.

## Problem

Regression: predict `price` (US dollars per night) for a listing. A price model could help hosts set a competitive price or help guests spot over-priced listings.

## Dataset

- `dataSP23.csv`: 27,379 listings, no missing values and no duplicate rows. The project does not document where the data originally came from.
- Features used (7): `neighbourhood_group`, `latitude`, `longitude`, `room_type`, `minimum_nights`, `calculated_host_listings_count`, `availability_365`
- Target: `price`
- Dropped columns: `id`, `name`, `host_id`, `host_name`, `neighbourhood`, `last_review`, `number_of_reviews`, `reviews_per_month`

## Approach

All steps are in `AirBnB.ipynb`.

1. Drop identifier, text, and review columns.
2. Check for missing values and duplicates, and flag price outliers with the 1.5 x IQR rule. The outliers are flagged only and stay in the data.
3. Label-encode `neighbourhood_group` and `room_type`.
4. Split off 20% as the test set, then split 20% of the rest into a third "safe" hold-out set. That leaves about 64% for training, 20% for testing, and 16% in the safe set, which is never used.
5. Standardize the features and fit a linear regression.
6. Evaluate with R² on the test set.

## Baseline

A model that always predicts the average price has an R² of about 0 by definition. Any useful model has to score clearly above 0.

## Results

| Model | Test R² |
|-------|---------|
| Baseline: always predict the mean price | about 0 |
| Linear regression | 0.142 |

The model explains about 14% of the variation in price. That beats the baseline, but most of the price differences are still unexplained. The notebook prints this number as "Accuracy", but for a regression model it is R².

## Limitations

- Only R² is reported. RMSE and MAE in dollars would show how far off a typical prediction is, and they are not computed.
- Price is right-skewed with extreme outliers (for example, $1,500 entire homes in Manhattan), and linear regression is sensitive to them. The outliers are flagged but not handled.
- Label encoding turns the boroughs and room types into 0, 1, 2, and so on. A linear model reads those as ordered numbers, but they are categories. One-hot encoding fits better.
- A single linear model cannot capture interactions such as room type in different boroughs. Tree-based models would be a natural next step.
- The 16% "safe" set is carved out but never used, so it is wasted data unless it serves as a final check.
- The `neighbourhood` column was dropped. Latitude and longitude carry some of that information, but a linear model cannot use them well.

## How to Run

```bash
cd 01-supervised/airbnb-rental-prices
pip install -r requirements.txt
jupyter lab
```

Open `AirBnB.ipynb` and run all cells. Keep `dataSP23.csv` in the same folder as the notebook.

## Credits

Based on a project from [tkarim45/Beginner-Data-Science-Projects](https://github.com/tkarim45/Beginner-Data-Science-Projects) (MIT License).
