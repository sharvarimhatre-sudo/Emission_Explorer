# Emission Explorer - Time Series Forecasting for CO2 Emissions

A comprehensive time series analysis and forecasting project focused on predicting CO2 emissions across different regions in the United States.

## Project Overview

This project analyzes historical CO2 emission data from 1996-2021 across multiple U.S. regions and applies various time series forecasting models to predict future emissions trends. The analysis includes data exploration, model evaluation, and comparison of different forecasting techniques.

## Data

- **Source**: U.S. CO2 Emission Dataset
- **Time Period**: 1996-2021
- **Coverage**: Total CO2 emissions from all sectors (excluding Alaska, Hawaii, and US-wide aggregates)
- **Fuel Types**: Coal, Natural Gas, Petroleum
- **Regional Divisions**: SERC, RFC, WECC, NPCC, MRO (electricity grid regions)

## Key Features

### Data Processing
- Filtering for relevant data (total emissions from major U.S. states)
- Time-based train/test split (2012 cutoff)
- Proper handling of missing values and data normalization

### Forecasting Models Evaluated

1. **ARIMA(1,0,0)** - Autoregressive Model
2. **ARIMA(0,0,2)** - Moving Average Model  
3. **Auto ARIMA** - Automatically selected optimal parameters
4. **Simple Exponential Smoothing** - Multiple smoothing levels (default, 0.2, 0.5)

### Performance Metrics

Models are evaluated using:
- Mean Absolute Error (MAE)
- Mean Absolute Percentage Error (MAPE)
- Root Mean Square Error (RMSE)
- R² Score

## Regional Analysis

The project includes detailed analysis for five major grid regions:
- SERC (Southeastern Electric Reliability Council)
- RFC (ReliabilityFirst Corporation)
- WECC (Western Electricity Coordinating Council)
- NPCC (Northeast Power Coordinating Council)
- MRO (Midwest Reliability Organization)

## Project Structure

```
Emission_Explorer/
├── Forecasting_Model.ipynb      # Main analysis notebook
├── data.csv                      # Raw emission data
├── README.md                     # This file
└── results/                      # Output analysis and plots
    └── model_evaluations/        # Performance metrics per region
```

## Requirements

- pandas
- numpy
- matplotlib
- seaborn
- statsmodels
- pmdarima
- scikit-learn

## Usage

1. Load the CO2 emissions data from CSV
2. Filter data for analysis period (1996-2021)
3. Remove Alaska, Hawaii, and US-wide totals
4. Split into training (≤2012) and testing (>2012) sets
5. Generate ACF/PACF plots to analyze stationarity
6. Train multiple forecasting models
7. Evaluate and compare model performance

## Key Findings

- Different regions show varying emission trends
- Fuel mix significantly impacts overall emissions
- Exponential smoothing and ARIMA models show competitive performance
- Model selection should be based on regional characteristics

## Model Comparison

Each region's analysis includes:
- ACF and PACF plots for stationarity assessment
- Multiple ARIMA configurations
- Exponential smoothing with different parameters
- Comprehensive evaluation metrics comparison

## Future Improvements

- Include external variables (population, economic indicators)
- Implement seasonal decomposition
- Test advanced models (Prophet, LSTM)
- Incorporate confidence intervals for predictions
- Regional-specific hyperparameter optimization

## Author

Shavari Mhatre and team 

## License

This project uses publicly available U.S. energy data.

## Notes

- Data from 2012 onwards is used for model validation
- All regional analyses follow consistent methodology
- Results include both statistical metrics and visual representations via ACF/PACF plots
