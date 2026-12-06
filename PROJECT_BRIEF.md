# Project Brief – Bike Rental Demand Prediction

## 1. Project Title
Predict Bike-Rental Demand Without Fooling Yourself

## 2. Project Background
Bike rental services need to understand customer demand to plan bike availability. This project uses synthetic data to explore demand patterns and evaluate simple forecasting and Machine Learning approaches.

## 3. Problem Statement
The objective is to predict daily bike rental demand using available information and compare Machine Learning predictions against simple baseline forecasting methods.

## 4. Project Objectives
- Generate 180 days of reproducible synthetic data.
- Explore demand patterns using statistical analysis and visualizations.
- Preserve chronological order when splitting the dataset.
- Establish naive forecasting baselines.
- Develop Linear Regression models.
- Evaluate predictions using Mean Absolute Error (MAE).
- Report findings and limitations honestly.

## 5. Intended User
A hypothetical bike rental operator who wants to understand daily rental demand and plan bike availability.

## 6. Decision Supported
The predictions could help the operator estimate next-day bike requirements. This is a simulated use case and has not been validated with real business data.

## 7. Dataset
- Number of records: 180 days
- Data type: Synthetic
- Random seed: 42
- Features: Day, weekday, temperature, rain and demand

## 8. Tools and Technologies
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab

## 9. Evaluation Metric
Mean Absolute Error (MAE) is used to measure the average absolute difference between actual and predicted demand.

## 10. Expected Outcome
Compare naive forecasting methods with Linear Regression models and identify their relative performance on validation and test data.

## 11. Project Limitation
The dataset is synthetic and the findings do not establish real-world forecasting performance.
