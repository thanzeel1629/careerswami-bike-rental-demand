# Experiment Log – Bike Rental Demand Prediction

## Experiment Details

**Project:** Bike Rental Demand Prediction

**Dataset:** 180 days of synthetic bike rental data

**Random Seed:** 42

**Evaluation Metric:** Mean Absolute Error (MAE)

## Experiment 1 – Dataset Generation

| Item | Result |
|---|---|
| Generator | generate_data.py |
| Random seed | 42 |
| Records generated | 180 |
| Reproducibility check | Passed |
| Dataset comparison | Identical |

## Experiment 2 – Baseline Models

Two naive forecasting approaches were evaluated on the validation dataset.

### Baseline A – Training Mean
Predicts the average demand calculated from the training dataset.

Validation MAE: 23.8083

### Baseline B – Yesterday's Demand
Uses the previous day's actual demand as the prediction for the next day.

Validation MAE: 12.3333

## Experiment 3 – Linear Regression

**Input Feature:** weekday

Validation MAE: 23.8251

## Experiment 4 – Improved Linear Regression

**Input Features:**
- weekday
- previous_demand

Validation MAE: 13.4904

## Validation Results Summary

| Model | Validation MAE |
|---|---:|
| Training Mean | 23.8083 |
| Yesterday's Demand | 12.3333 |
| Linear Regression | 23.8251 |
| Improved Linear Regression | 13.4904 |

## Experiment 5 – Final Test Evaluation

The selected improved Linear Regression model and the naive baseline were evaluated on the final test dataset.

| Model | Test MAE |
|---|---:|
| Improved Linear Regression | 12.9628 |
| Yesterday's Demand | 15.0333 |

## Final Observations

- Yesterday's Demand performed best on the validation dataset.
- Improved Linear Regression performed better than the baseline on the final test dataset.
- Linear Regression using only weekday performed worse than the naive baseline.
- Results differed between validation and test datasets.

## Evaluation Note

The test dataset was reserved for final evaluation. The model was not tuned using test results.

The previous-day demand feature assumes actual previous-day demand is available before each next-day prediction.

## Conclusion

The experiments demonstrate why baseline comparison and chronological validation are important in time-series prediction tasks.
