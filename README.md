# House Prices datasets

This repository currently contains two separate housing datasets for data-analysis or machine-learning practice. They describe different places and different kinds of observations; they are not a combined dataset and should not be joined together.

## Files

| File | Contents | Rows | Columns |
| --- | --- | ---: | ---: |
| [`house_prices.csv`](house_prices.csv) | Numeric property features and a `SalePrice` target for individual house sales. The columns resemble Ames, Iowa house-price data, but the exact source of this copy is not recorded. | 1,379 | 35 |
| [`california_housing_train.csv`](california_housing_train.csv) | Geographic housing aggregates with location, housing-age, room, household, income, and median-house-value fields. | 17,000 | 9 |

### `house_prices.csv`

The file includes features such as lot area, quality and condition ratings, year built, room and bathroom counts, garage measurements, and sale year. `SalePrice` is the apparent value to predict in a regression exercise.

The repository does not record where this particular 1,379-row, 35-column extract came from. Its columns resemble the Ames Housing data used in Kaggle's [House Prices: Advanced Regression Techniques](https://www.kaggle.com/competitions/house-prices-advanced-regression-techniques) competition. Treat that as a possible reference, not verified provenance.

### `california_housing_train.csv`

The file has the columns `longitude`, `latitude`, `housing_median_age`, `total_rooms`, `total_bedrooms`, `population`, `households`, `median_income`, and `median_house_value`. These are area-level aggregates rather than individual home-sale records.

The filename and schema match the [California housing training CSV published for Google's Machine Learning Crash Course](https://download.mlcc.google.com/mledu-datasets/california_housing_train.csv). The repository does not record when or how its copy was obtained.

## How the files relate

These are independent datasets: one describes individual house sales and the other describes California housing aggregates. Their fields, geographic coverage, and observation units differ, so they are not directly comparable or joinable. The common theme is housing; the repository does not include analysis code or establish a shared experiment.

## Sources and licensing

No dataset citations or license information were included with these files, and this repository has no `LICENSE` file. The source references above do not establish the license for the copies stored here. Check the original source's terms and confirm the provenance before redistributing either dataset or treating it as licensed for a particular use. Do not assume that the repository or data are public domain.

## Working with the CSVs

Both files are headered CSVs and can be opened in a spreadsheet or loaded with a data-analysis library. For example, with pandas installed:

```python
import pandas as pd

sales = pd.read_csv("house_prices.csv")
california = pd.read_csv("california_housing_train.csv")

print(sales.shape, sales.columns.tolist())
print(california.shape, california.columns.tolist())
```
