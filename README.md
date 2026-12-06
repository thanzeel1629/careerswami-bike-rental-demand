# Bike Rental Demand Prediction

**CareerSwami – Data Science & Machine Learning Internship**

## 1. Project Overview

This project focuses on predicting bike rental demand using Python and Machine Learning techniques.

The project uses 180 days of synthetic bike rental data to understand how different factors influence bike rental demand and to evaluate prediction models.

The main objective is to build a reliable prediction approach and compare Machine Learning models against simple baseline forecasting methods.

## 2. Project Objectives

- Generate a reproducible dataset containing 180 days of data.
- Perform Exploratory Data Analysis (EDA).
- Understand the relationship between temperature, rain, weekdays and bike demand.
- Split the dataset into training, validation and testing sets.
- Build naive forecasting baselines.
- Develop Linear Regression models.
- Evaluate model performance using Mean Absolute Error (MAE).
- Compare Machine Learning predictions with baseline predictions.

## 3. Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab
- GitHub

## 4. Dataset Description

The dataset contains 180 days of synthetic bike rental information.

### Dataset Features

| Feature | Description |
|---|---|
| day | Sequential day number |
| weekday | Day of the week (0–6) |
| temp | Temperature value |
| rain | Rain indicator (1 = Rain, 0 = No Rain) |
| demand | Number of bikes rented |

### Dataset Generation

The dataset is generated using Python with a fixed random seed of 42 to ensure reproducibility.

The demand is generated using temperature, rain, weekday and random noise.

## 5. Project Methodology

### Step 1 – Dataset Generation

Generated 180 days of synthetic bike rental data using Python.

### Step 2 – Reproducibility Check

Executed the data generation script multiple times and verified that the generated datasets were identical.

### Step 3 – Exploratory Data Analysis (EDA)

Performed statistical analysis and created visualizations to understand:

- Bike rental demand distribution.
- Temperature versus bike demand.
- Rain versus bike demand.
- Weekday versus bike demand.

### Step 4 – Data Splitting

The dataset was divided sequentially.

| Dataset | Day Range | Records |
|---|---|---:|
| Training | 1–120 | 120 |
| Validation | 121–150 | 30 |
| Testing | 151–180 | 30 |

Random shuffling was avoided to preserve time order.

### Step 5 – Baseline Models

Two naive forecasting approaches were evaluated:

1. Training Mean – Predicts the average demand from the training dataset.
2. Yesterday's Demand – Uses the previous day's actual demand to predict the next day.

### Step 6 – Machine Learning Models

Two Linear Regression models were developed:

- Linear Regression using weekday as a feature.
- Improved Linear Regression using weekday and previous-day demand.

### Step 7 – Model Evaluation

All models were evaluated using Mean Absolute Error (MAE).

A lower MAE indicates better prediction performance.

## 6. Model Performance

### Validation Results

| Model | MAE |
|---|---:|
| Training Mean | 23.81 |
| Yesterday's Demand | 12.33 |
| Linear Regression | 23.83 |
| Improved Linear Regression | 13.49 |

### Test Results

| Model | MAE |
|---|---:|
| Improved Linear Regression | 12.96 |
| Yesterday's Demand | 15.03 |

### Result Analysis

- Yesterday's Demand achieved the lowest validation MAE of 12.33.
- Improved Linear Regression achieved a validation MAE of 13.49.
- Improved Linear Regression achieved a test MAE of 12.96.
- On the test dataset, Improved Linear Regression performed better than Yesterday's Demand baseline.

The previous-day demand feature assumes that the previous day's actual demand is available when making each next-day prediction.

## 7. Conclusion

This project demonstrates the process of generating data, performing exploratory analysis, building baseline forecasting methods and developing Machine Learning models.

The Improved Linear Regression model performed better than the naive baseline on the final test dataset, although it did not outperform the baseline on validation data.

The project highlights the importance of time-based data splitting, baseline comparison and honest model evaluation.

## 8. Limitations

- The dataset is synthetic and contains only 180 days of data.
- The results do not establish real-world bike rental forecasting performance.
- The models use a limited number of input features.
- Prediction performance may differ when applied to real-world datasets.
- The improved model assumes previous-day actual demand is available.

## 9. Project Files

| File | Description |
|---|---|
| `Bike_rental_project.ipynb` | Complete project implementation |
| `generate_data.py` | Dataset generation script |
| `bike_demand.csv` | Generated bike rental dataset |
| `README.md` | Project documentation |

## 10. Author

**Thanzeel Ahmed**

CareerSwami – Data Science & Machine Learning Internship

**Project:** Predict Bike-Rental Demand Without Fooling Yourself

---

*This project uses synthetic data for educational and internship purposes.*
