# Iranian Car Price Prediction: Quick, Saina and Tiba

A practice machine-learning project that predicts the **asking price** of used Quick, Saina and Tiba cars from Iranian listing data.

## Project story

The project was initially intended to include several Iranian car brands. A chart of the data showed three separate price groups, suggesting that one regression line would not describe all brands well. The scope was therefore narrowed to three similar Saipa models so that the effects of production year, mileage, trim and car condition could be studied more precisely.

## Data

- Training data: 10,000 Divar listings for Quick, Saina and Tiba
- External test data: unseen Divar listings and unseen Sheypoor listings
- Target: `gheymat`, the asking price in tomans
- Main features: production year, mileage, model, trim, paint, chassis condition, gearbox, colour, fuel type, insurance and options

Raw data files are not included in this repository. To run the notebook, place these files in `data/`:

```text
data/train.csv
data/divar_unseen.csv
data/sheypoor_unseen.csv
```

## Method

The notebook builds the model step by step:

1. Linear regression using only production year and mileage
2. Linear regression with car-condition features
3. Degree-2 polynomial features with standard scaling and Ridge regression (`alpha=10`)
4. Log-transformed target price
5. Evaluation on an internal test set and unseen Divar and Sheypoor listings
6. Supplementary comparison with a median baseline and Random Forest

Degree-2 features allow curved effects and interactions, such as the effect of mileage depending on production year. Ridge penalizes very large coefficients, reducing overfitting when many polynomial features are created.

## Results

| Model / dataset | R² | MAPE |
|---|---:|---:|
| Linear regression: year + mileage, internal test | 0.719 | — |
| Linear regression: condition features, internal test | 0.782 | — |
| Polynomial Ridge, internal test | 0.818 | 4.79% |
| Polynomial Ridge, unseen Divar | 0.841 | 4.66% |
| Polynomial Ridge, unseen Sheypoor | 0.810 | 5.03% |

Supplementary comparison on the same cleaned unseen Divar listings:

| Model | R² | MAPE |
|---|---:|---:|
| Median price of same model/year | 0.743 | 5.93% |
| Polynomial Ridge | 0.841 | 4.66% |
| Random Forest | 0.823 | 4.97% |

![Model comparison](figures/model_comparison.svg)

## Cleaning decisions

- Removed duplicate listings.
- Made mileage broadly consistent with car age, assuming roughly 20,000 km per year.
- Removed impossible production years for each model.
- Removed prices far from the median of the same model/year group.
- Kept prices between 950 million and 2.5 billion tomans to remove abnormal listings.

## Limitations

- Asking prices are not final sale prices.
- Condition fields are entered by sellers and may be inaccurate.
- Unknown condition is treated as bad; this is an assumption.
- Inflation and sudden market changes will cause model drift.
- The model applies only to Quick, Saina and Tiba listings from the collection period.
- There is no user interface; this is an analysis and modelling project.

## How to run

```bash
pip install -r requirements.txt
```

Then open `notebooks/car_price_prediction.ipynb` and run all cells from top to bottom.

## Project status

Practice and learning project, not a production pricing system.
