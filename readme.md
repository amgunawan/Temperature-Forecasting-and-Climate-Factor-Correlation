# 🌡️ Temperature Forecasting and Climate Factor Correlation Using Time Series Models

A comparative study of time series forecasting models applied to daily climate data from Delhi, India. This project is part of the **ISB02303402 Data Science (ALP)** course.

---

## 📁 Repository Structure

```
├── python-notebook.ipynb           # Main analysis notebook
├── DailyDelhiClimateTrain.csv      # Training dataset
├── DailyDelhiClimateTest.csv       # Testing dataset
└── README.md
```

---

## 📊 Dataset

The datasets contain daily climate records from Delhi, sourced from [Kaggle – Daily Climate Time Series Data](https://www.kaggle.com/datasets/sumanthvrao/daily-climate-time-series-data).

| File                         | Description                         |
| ---------------------------- | ----------------------------------- |
| `DailyDelhiClimateTrain.csv` | Training data (Jan 2013 – Apr 2017) |
| `DailyDelhiClimateTest.csv`  | Testing data (Apr 2017 – Apr 2017)  |

**Features:**

| Column         | Description               | Unit       |
| -------------- | ------------------------- | ---------- |
| `date`         | Date of observation       | YYYY-MM-DD |
| `meantemp`     | Mean temperature          | °C         |
| `humidity`     | Mean humidity             | g/m³       |
| `wind_speed`   | Mean wind speed           | km/h       |
| `meanpressure` | Mean atmospheric pressure | hPa        |

---

## 🔍 Project Overview

### 1. Data Preparation

- Combined train and test datasets for preprocessing
- Converted `date` column to datetime and set as index
- Removed duplicate rows based on date
- Handled outliers in `meanpressure` (replaced extreme max value with second-highest; replaced negative values with 0)
- Resampled daily data to **monthly averages** for smoother time series modeling

### 2. Exploratory Data Analysis (EDA)

- Time series plot of mean temperature showing clear seasonal cycles
- Multi-panel plots comparing all four climate variables over time
- Distribution histograms revealing bimodal temperature distribution
- Seasonal decomposition (additive model, period = 12 months) into trend, seasonality, and residuals

### 3. Time Series Modeling

Three forecasting models were trained on 80% of the data and evaluated on the remaining 20%:

#### 🔹 SARIMA (Seasonal AutoRegressive Integrated Moving Average)

- Used `pmdarima.auto_arima` for automatic hyperparameter selection
- Captures seasonal patterns via seasonal order (m=12)

#### 🔹 Triple Exponential Smoothing (Holt-Winters)

- Additive trend and additive seasonal components
- Seasonal period = 12 months

#### 🔹 Random Forest Regressor

- Lag features (12 lags) used as predictors
- 100 estimators, random state = 42
- Iterative one-step-ahead forecasting

### 4. Model Comparison

| Model         | MSE   | MAPE   | Interpretation            |
| ------------- | ----- | ------ | ------------------------- |
| **SARIMA**    | ~1.61 | ~3.73% | ✅ Best — Highly Accurate |
| Holt-Winters  | ~2.35 | ~4.90% | ✅ Highly Accurate        |
| Random Forest | ~4.89 | ~7.70% | ✅ Highly Accurate        |

> All three models achieved MAPE < 10%, qualifying as **highly accurate** forecasting models. **SARIMA** performed best overall.

### 5. Correlation Analysis

Pearson correlation tests between mean temperature and other variables:

| Variable Pair          | Correlation | Direction | Significance           |
| ---------------------- | ----------- | --------- | ---------------------- |
| Temp vs. Humidity      | -0.611      | Negative  | Significant (p < 0.05) |
| Temp vs. Wind Speed    | +0.639      | Positive  | Significant (p < 0.05) |
| Temp vs. Mean Pressure | -0.577      | Negative  | Significant (p < 0.05) |

---

## 🛠️ Requirements

```
pandas
numpy
matplotlib
seaborn
statsmodels
pmdarima
scikit-learn
scipy
```

Install all dependencies with:

```bash
pip install pandas numpy matplotlib seaborn statsmodels pmdarima scikit-learn scipy
```

---

## 🚀 How to Run

1. Clone this repository:

   ```bash
   git clone https://github.com/amgunawan/Temperature-Forecasting-and-Climate-Factor-Correlation.git
   cd Temperature-Forecasting-and-Climate-Factor-Correlation
   ```

2. Install dependencies:

   ```bash
   pip install pandas numpy matplotlib seaborn statsmodels pmdarima scikit-learn scipy
   ```

3. Open the notebook:

   ```bash
   jupyter notebook python-notebook.ipynb
   ```

4. Run all cells in order (Kernel → Restart & Run All).

> **Note:** Make sure `DailyDelhiClimateTrain.csv` and `DailyDelhiClimateTest.csv` are in the same directory as the notebook.

---

## 📌 Key Findings

- Delhi's mean temperature shows a **strong annual seasonal pattern**, peaking in summer and dropping in winter.
- **SARIMA** is the best model for this dataset, with MAPE of ~3.73%, outperforming both Holt-Winters and Random Forest.
- All three models are suitable for production use, as all achieved MAPE < 10%.
- Temperature is **negatively correlated** with humidity and pressure, and **positively correlated** with wind speed — all relationships are statistically significant.
