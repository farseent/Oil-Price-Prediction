# Oil Price Prediction Using Machine Learning

## Project Overview

This project predicts **Brent crude oil prices** using machine learning techniques and geopolitical event data.
Oil prices are influenced by multiple factors such as economic indicators, market volatility, and geopolitical events.
The goal of this project is to build a model that can accurately predict oil prices using historical data and external indicators.

The model achieved **high prediction accuracy with an R² score of approximately 0.96**, demonstrating strong predictive performance.

---

## Dataset

The dataset used in this project includes:

1. **Global Oil Price Data**
2. **Geopolitical Event Timeline**

### Key Features

* **Brent Price** – Target variable (oil price to predict)
* **WTI Price**
* **DXY Index** – US Dollar Index
* **VIX** – Market volatility index
* **GPR Index** – Geopolitical Risk Index
* **Lag Features** – Previous oil prices
* **Volatility Indicators**
* **Geopolitical Events** – War, sanctions, disasters, etc.

Total observations: **4047 records**

---

## Project Workflow

### 1. Data Loading

The dataset was loaded using **Pandas** and inspected for missing values and structure.

### 2. Data Preprocessing

Several preprocessing steps were applied:

* Converted **date column to datetime**
* Generated **time-based features**
* Removed unnecessary columns
* Converted categorical features into numeric form using **one-hot encoding**

### 3. Feature Engineering

Additional predictive features were used:

* Lag features (`brent_lag_1`, `brent_lag_3`, `brent_lag_7`)
* Volatility indicators
* Macroeconomic indicators
* Geopolitical event indicators

These features help the model capture **temporal and geopolitical influences on oil prices**.

### 4. Train-Test Split

The dataset was split into:

* **80% Training data**
* **20% Testing data**

Since this is time-series data, **shuffling was disabled** to preserve chronological order.

### 5. Model Selection

The model used in this project:

**XGBoost Regressor**

XGBoost is a powerful gradient boosting algorithm known for high performance in structured data problems.

### Model Parameters

* n_estimators = 300
* learning_rate = 0.05
* max_depth = 6
* subsample = 0.8
* colsample_bytree = 0.8

---

## Model Evaluation

The model was evaluated using standard regression metrics.

| Metric                        | Value  |
| ----------------------------- | ------ |
| MAE (Mean Absolute Error)     | 1.21   |
| RMSE (Root Mean Square Error) | 1.67   |
| R² Score                      | 0.9599 |

### Interpretation

* **MAE ≈ 1.21**
  On average, predictions are off by about **$1.21**.

* **RMSE ≈ 1.67**
  Indicates small prediction errors.

* **R² ≈ 0.96**
  The model explains **96% of the variance** in Brent oil prices.

This indicates **strong predictive capability**.

---

## Technologies Used

* Python
* Pandas
* NumPy
* Scikit-learn
* XGBoost
* Matplotlib

---

## Project Structure

```
project/
│
├── data/
│   ├── oil_geopolitics_dataset_2010_2026.csv
│   └── geopolitical_events_timeline.csv
│
├── notebooks/
│   └── oil_price_prediction.ipynb
│
├── README.md
```

---

## Future Improvements

Possible improvements for the project include:

* Using **LSTM or GRU deep learning models**
* Incorporating **global supply-demand indicators**
* Adding **OPEC production data**
* Including **inflation and interest rate indicators**
* Applying **hyperparameter tuning for further optimization**

---

## Conclusion

This project demonstrates how **machine learning and geopolitical data can be used to predict oil price movements**.
The XGBoost model achieved **high accuracy (R² ≈ 0.96)**, showing that combining economic indicators with event data can significantly improve forecasting performance.

---

## Author

**Farseen T**
