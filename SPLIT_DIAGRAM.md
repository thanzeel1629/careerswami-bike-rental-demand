# Time-Based Data Split Diagram

## Dataset Split

The 180-day dataset is divided chronologically into three sections.

```text
DAY 1                    DAY 120  DAY 121       DAY 150  DAY 151       DAY 180
 |--------------------------|--------|--------------|--------|--------------|
          TRAINING             VALIDATION              TEST
           120 days              30 days              30 days
```

## Split Details

| Dataset | Day Range | Records | Purpose |
|---|---|---:|---|
| Training | 1–120 | 120 | Model training |
| Validation | 121–150 | 30 | Model comparison |
| Testing | 151–180 | 30 | Final evaluation |

## Feature Engineering Note

The previous-day demand feature is created using a one-day shift.

The first dataset row does not have a previous-day demand value and is removed.

Therefore, the feature-engineered training dataset contains 119 records, while validation and testing each contain 30 records.

## Data Leakage Prevention
- The dataset is not randomly shuffled.
- Training data comes before validation data.
- Test data is kept separate until final evaluation.
- Model selection is based on validation results.
- The final test results are reported without further model tuning.

## Forecasting Assumption
Previous-day actual demand is assumed to become available before the next day's prediction. This is a rolling one-day-ahead forecasting setup.
