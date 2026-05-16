# Aquifer Depth Prediction (Time Series)

This project explores **time series analysis and forecasting** to predict **depth to groundwater** using historical environmental signals.

The main workflow is implemented in `project.ipynb` and uses the dataset `Aquifer_Petrignano.csv`.

---

## Dataset

File: `Aquifer_Petrignano.csv`

After preprocessing inside the notebook, the following column names are used:

- `date`: Date of observation
- `rainfall`: Rainfall (mm)
- `depth_to_groundwater`: Target variable (groundwater depth / aquifer level)
- `temperature`: Temperature (°C)
- `drainage_volume`: Volume (m³)
- `river_hydrometry`: River groundwater-related hydrometry level

> Missing value strategy includes forward fill and interpolation (as shown in the notebook), plus handling special zeros for specific columns.

---

## Project Goals

1. Understand and visualize the dataset.
2. Perform time-series preprocessing (resampling, missing value handling).
3. Check stationarity using:
   - Rolling mean/std
   - Augmented Dickey-Fuller (ADF) test
4. Engineer time-based features (calendar features, cyclic encodings) and seasonal decomposition components.
5. Train and compare forecasting models:
   - **Univariate**: Prophet, ARIMA, Auto-ARIMA, LSTM
   - **Multivariate**: Multivariate Prophet (with additional regressors)

---

## Notebook Workflow (high-level)

### 1) Data Loading & Cleaning
- Load CSV
- Filter invalid/empty target rows
- Drop unused columns
- Rename columns to consistent schema
- Parse `date` as datetime

### 2) Exploratory Data Analysis (EDA)
- Visualize each feature over time
- Display missing values heatmap
- Inspect relationships using correlation matrices

### 3) Time Series Preprocessing
- Sort by date
- Resample data to **weekly frequency (7D)** via `.resample(...).mean()`
- Handle missing values via interpolation/ffill

### 4) Stationarity
- Rolling window statistics (to assess changing mean/variance)
- ADF test for each relevant series

### 5) Transformations / Feature Engineering
- Log transform and differencing (where needed)
- Add calendar features: `year`, `month`, `day`, `week_of_year`, `quarter`, `season`
- Encode cyclic month via `month_sin` and `month_cos`
- Seasonal decomposition (`seasonal_decompose`) using a period of **52 weeks**
- Create lagged seasonal components (shifted seasonal features)

### 6) Modeling & Evaluation

**Univariate time series** (`depth_to_groundwater` only):
- Prophet
- ARIMA
- Auto-ARIMA
- LSTM (sequence modeling with a rolling window)

**Multivariate time series** (depth + regressors):
- Multivariate Prophet with regressors:
  - `rainfall`
  - `temperature`
  - `drainage_volume`
  - `river_hydrometry`

---

## Notes / Observations

- The notebook indicates the best results come from:
  - **Univariate LSTM** (weekly data, rolling window ≈ 1 year)
  - **Multivariate Prophet**

---

## How to Run

1. Open `project.ipynb` in VSCode/Jupyter.
2. Ensure you have the required Python packages installed.
3. Run cells in order.

If you run it locally (outside Kaggle), update any hard-coded CSV paths if needed.

---

## Requirements (typical)

The notebook uses common scientific + time-series libraries such as:

- `pandas`, `numpy`
- `matplotlib`, `seaborn`
- `scikit-learn`
- `statsmodels`
- `prophet`
- `pmdarima`
- `tensorflow` / `keras`

---

## License

Add your preferred license information here (e.g., MIT).

