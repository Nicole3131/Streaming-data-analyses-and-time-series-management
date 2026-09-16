https://htmlpreview.github.io/?https://github.com/Nicole3131/Streaming-data-analyses-and-time-series-management/blob/a4148b709350667d7a5f9ea78fe0a80bb5b25d81/ProgettoTS.html

## 🚶‍♂️ Pedestrian Traffic Forecasting for Urban Planning

This repository contains an advanced time series forecasting project developed in R. The primary objective is to model and predict hourly pedestrian traffic on a public Australian street for a 60-day horizon (1,439 observations) to support urban planning and public safety initiatives.

## 🛠 Methodology & Feature Engineering

The underlying dataset exhibited high intraday volatility and nested seasonalities. The data preparation pipeline included:
* **Latency Correction:** Snapped raw sensor timestamps to the nearest exact hour to guarantee index regularity.
* **Variance Stabilization:** Applied logarithmic transformations to correct strong heteroscedasticity (a 0.94 correlation between daily mean and variance).
* **Exogenous Regressors:** Engineered custom Australian holiday calendars (e.g., Easter, Christmas, bridge days) and Fourier series to effectively map structural breaks and annual baselines.

## 🧠 Modeling Frameworks

To ensure a rigorous analysis, three distinct frameworks were implemented and evaluated:
* **ARIMA (Dynamic Harmonic Regression):** Contrasted a 24-independent-models strategy against a Full Multi-Seasonal (MSTS) approach. The final ARIMA(3,0,1) model utilized Fourier terms to successfully capture 24-hour and 168-hour cycles.
* **Unobserved Components Model (UCM):** Utilized Kalman Filtering and Smoothing to decompose the series into an interpretable stochastic local linear trend and seasonal harmonics.
* **Machine Learning (XGBoost):** Leveraged gradient boosted decision trees trained on temporal matrices to capture complex, non-linear interactions, such as Friday/Saturday traffic drops.

## 📊 Key Results

* The Full MSTS ARIMA model provided strong historical alignment and temporal cohesion, achieving a Mean Absolute Error (MAE) of 25.81.
* The XGBoost algorithm demonstrated superior predictive accuracy, excelling at managing abrupt regime changes without requiring the strict stationarity assumptions of classical linear models.
