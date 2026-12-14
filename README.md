# Weather Temperature Prediction Using SimpleRNN

## Project Overview

This project develops a Simple Recurrent Neural Network (SimpleRNN) to
predict the next day's temperature from historical weather observations.
The previous 7 days of weather data are used to predict the following
day's temperature.

## Objectives

-   Explore and understand historical weather data.
-   Clean and preprocess hourly weather observations.
-   Convert hourly observations into daily records.
-   Scale the selected numerical features.
-   Create 7-day time-series sequences.
-   Train a SimpleRNN model.
-   Evaluate predictions using RMSE, MAE, and R².
-   Visualize actual and predicted temperatures.
-   Demonstrate a next-7-day forecasting workflow.

## Dataset

**Dataset:** Weather History / Dark Sky historical weather dataset\
**Common filename:** `weatherHistory.csv`\
The dataset used in this project contains approximately 96,429 hourly
records. The exact number of daily records depends on preprocessing and
resampling.

Relevant columns include: - `Formatted Date` - `Temperature (C)` -
`Humidity` - `Wind Speed (km/h)` - `Pressure (millibars)` - Other
descriptive weather columns such as `Summary`, `Precip Type`,
`Visibility (km)`, and `Daily Summary`.

## Features and Target

**Input features (4):** 1. Temperature (C) 2. Humidity 3. Wind Speed
(km/h) 4. Pressure (millibars)

**Target:** Next day's `Temperature (C)`.

The date column is used to sort and index observations. It is not passed
to the model as a numerical feature.

## End-to-End Workflow

### 1. Import Libraries

Python libraries used: - Pandas and NumPy for data handling. -
Matplotlib for visualization. - Scikit-learn for scaling and evaluation
metrics. - TensorFlow/Keras for the SimpleRNN model.

### 2. Load and Understand the Dataset

-   Load the CSV file using Pandas.
-   Display the first 10 rows.
-   Inspect shape, columns, data types, and descriptive statistics.
-   Check missing values and unusual values.

### 3. Data Cleaning

-   Convert `Formatted Date` to datetime.
-   Sort the records chronologically.
-   Select the date and four weather features.
-   Handle missing values appropriately.
-   Treat zeros carefully: zero temperature and zero wind speed can be
    valid observations. Zero pressure is invalid and should be
    investigated and treated as missing.
-   Set the date column as the index.

### 4. Hourly-to-Daily Resampling

The source data is hourly. Resample it to daily frequency using the
daily mean of the selected numerical features. This ensures that a
7-step sequence represents 7 days rather than 7 hours.

### 5. Exploratory Data Analysis

Plot daily temperature over time to inspect trends and variation.

### 6. Feature Scaling

Apply `MinMaxScaler` to the four input features and the temperature
target. Fit the scalers on the training period only, then transform the
chronological series to avoid data leakage.

### 7. Sequence Creation

Use a sequence length of 7: - Input: the previous 7 days of temperature,
humidity, wind speed, and pressure. - Target: temperature on the next
day. - Model input shape: `(7, 4)`.

### 8. Train, Validation, and Test Split

Split sequences chronologically: - 70% training - 15% validation - 15%
testing

Do not randomly shuffle time-series data before splitting.

### 9. SimpleRNN Architecture

``` text
Input: 7 days × 4 weather features
              |
       SimpleRNN (64 units, tanh)
              |
         Dropout (0.2)
              |
           Dense (1)
              |
  Predicted next-day temperature
```

### 10. Model Compilation and Training

-   Optimizer: Adam
-   Loss: Mean Squared Error (MSE)
-   Training metric: Mean Absolute Error (MAE)
-   Batch size: 32
-   Maximum epochs: 100
-   Early stopping monitors validation loss and restores the best
    weights.

Plot training loss and validation loss to inspect learning.

### 11. Model Evaluation

Reported test-set results from the current model run:

  Metric                Result
  ---------- -----------------
  RMSE                  1.9485
  MAE                   1.4840
  R² Score     0.9469 (94.69%)

**Interpretation** - RMSE of 1.9485 °C indicates a root mean squared
prediction error of approximately 1.95 °C. - MAE of 1.4840 °C means the
average absolute prediction error is approximately 1.48 °C. - R² of
0.9469 means the model explains approximately 94.69% of the variation in
the test-set temperature values.

These metrics belong to the reported run; results may vary with changes
to the data, preprocessing, split, or training.

### 12. Actual vs Predicted Visualization

Plot actual test temperatures and predicted temperatures on the same
graph to compare model performance over time.

### 13. Next 7-Day Forecast

The latest 7-day sequence can be used iteratively to produce a multi-day
forecast. If future humidity, wind speed, and pressure are unavailable
and the last observed values are reused, clearly describe the result as
an approximate forecast based on that assumption.

## Technologies Used

-   Python
-   Google Colab / Jupyter Notebook
-   Pandas, NumPy
-   Matplotlib
-   Scikit-learn
-   TensorFlow / Keras
-   SimpleRNN

## Installation

``` bash
pip install pandas numpy matplotlib scikit-learn tensorflow
```

## How to Run

1.  Obtain the weather-history CSV dataset.
2.  Open the notebook in Google Colab or Jupyter Notebook.
3.  Upload the CSV file or update the file path.
4.  Run notebook cells in order: loading, exploration, cleaning, daily
    resampling, scaling, sequence creation, splitting, model building,
    training, evaluation, and forecasting.
5.  Review the loss plot, evaluation metrics, and
    actual-versus-predicted graph.

## Suggested Repository Structure

``` text
Weather-Temperature-Prediction/
├── README.md
├── weatherHistory.csv
└── Weather_Temperature_Prediction.ipynb
```

The filenames above are suggestions; replace them with the actual
filenames in your repository.

## Conclusion

This project applies a SimpleRNN model to next-day temperature
prediction using historical temperature, humidity, wind speed, and
atmospheric pressure. Hourly observations are converted into daily
records and organized into 7-day sequences. In the reported test run,
the model achieved RMSE 1.9485, MAE 1.4840, and R² 0.9469. The project
demonstrates time-series preprocessing, feature scaling, recurrent
neural network modelling, evaluation, and temperature forecasting.

## Limitations

-   Scores apply to the specific test split and training run and may
    vary.
-   Historical data may not represent current local weather.
-   Multi-day forecasts depend on future weather input availability or
    assumptions.
-   This is an educational project, not an official weather forecasting
    service.

## Author

Add your name, GitHub profile, and project links here.
