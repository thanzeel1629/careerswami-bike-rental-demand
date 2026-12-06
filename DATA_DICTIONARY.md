# Data Dictionary – Bike Rental Demand

## Dataset Overview
The dataset contains 180 sequential days of synthetic bike rental information.

| Column | Data Type | Description | Availability |
|---|---|---|---|
| day | Integer | Sequential day number from 1 to 180 | Known in advance |
| weekday | Integer | Day of the week, represented from 0 to 6 | Known in advance |
| temp | Float | Temperature recorded for the day | Not known before the day starts |
| rain | Integer | Rain indicator: 1 for rain and 0 for no rain | Not known before the day starts |
| demand | Integer | Number of bikes rented during the day | Known after the day ends |

## Additional Feature Used

| Feature | Description | Availability |
|---|---|---|
| previous_demand | Previous day's actual bike rental demand | Known after the previous day ends |

## Data Generation
- Total records: 180
- Random seed: 42
- Generation method: Python random module
- Dataset type: Synthetic

## Important Feature Availability Decision

Same-day temperature and rain are not used as prediction features because they are not assumed to be available before the day starts.

The improved Linear Regression model uses weekday and previous-day demand.

This model assumes that the previous day's actual demand is available when making the next day's prediction.

## Target Variable
The target variable is `demand`, representing the daily number of rented bikes.
