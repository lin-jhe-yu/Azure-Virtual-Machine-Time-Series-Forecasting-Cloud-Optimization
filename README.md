# Azure VM Time Series Analysis: Optimizing Cloud Resource Allocation

> Forecast-driven resource allocation for large-scale cloud systems — reducing waste and preventing overload.

---

## Product Demo

Watch a live demo of the system we built in action  
*(Click the image below to play the video)*

[![Watch the demo](https://img.youtube.com/vi/39ACc8nZ1_4/maxresdefault.jpg)](https://www.youtube.com/watch?v=39ACc8nZ1_4)

---

## Executive Summary

**Problem:**  
Cloud providers and enterprises lose significant capital due to inefficient VM resource allocation:
- Underutilized VMs → wasted cost  
- Overloaded VMs → performance degradation & failure  

**Impact:**  
Our predictive time-series system enables **proactive allocation**, saving an estimated:

> 💰 **$500,000 annually (per 500 VMs)**

---

## Solution Overview

We built a **time-series forecasting pipeline** to predict CPU utilization using historical patterns and system signals.

### Methodology

- **Time Series Diagnostics**
  - ADF test (stationarity)
  - Spectral analysis (seasonality detection)

- **Statistical Models**
  - Seasonal Naive  
  - Holt-Winters  
  - SARIMA  

- **Advanced Models**
  - **SARIMAX** (with exogenous variables)
  - **VAR** (multivariate system dynamics)
  - TBATS(8, 24)
  - Gradient Boosting (lag, hour, day of the week)

---

## Tech Stack

- **Language:** Python  
- **Modeling:** Statsmodels (SARIMAX, VAR, Holt-Winters), Gradient Boosting  
- **Deployment:** Streamlit (interactive analytics dashboard)  

---

## Data Overview

- **Dataset:** Azure Public Dataset (cloud telemetry)  
- **Scale:**  
  - 235GB raw data  
  - ~2 billion CPU records  

- **Coverage:**  
  - 2.6 million VMs  
  - 30 days  
  - 5-minute intervals  

---

## Key Insights

- **Strong Seasonality:**  
  Identified a dominant **8-hour usage cycle**

- **Exogenous Signals Matter:**  
  Including `min_cpu` significantly improves forecasting accuracy  

- **No One-Size-Fits-All:**  
  VM behavior varies → requires **per-VM modeling strategies**

---

## Technical Deep Dive

### Best Model

- **SARIMAX + min_cpu (exogenous variable)**  
- **RMSE: 0.34**

### ML vs Statistical Models

| Model                | RMSE |
|---------------------|------|
| SARIMAX             | 0.34 |
| Gradient Boosting   | 0.57 |

- Classical time-series models outperformed ML for structured temporal data

---

### Model Validation

- **Ljung-Box p-value:** 0.927  
  → Residuals are independent (white noise)

- **Residual Distribution:**  
  → Centered at zero (unbiased predictions)

---

### Multivariate Modeling

- **VAR(8)** modeling:
  - `avg_cpu`
  - `min_cpu`
  - `max_cpu`

→ Enables **system-wide forecasting** instead of isolated predictions

---

## Recommendations

- **Proactive Resource Allocation**  
  Prevent underutilization and overload using forecasts  

- **Leverage Baseline Signals**  
  Use `min_cpu` from logs to boost model performance  

---

## Future Work

- **Real-Time Monitoring**  
  Live diagnostics via Streamlit dashboard  

- **Automated Model Selection ("Gatekeeper")**  
  Automatically determine forecasting suitability using:
  - Stationarity tests  
  - White noise checks  

---

## Team

- Ryan Chen  
- Sami  
- Jack  
- Lawrence Lin *(Advanced Modeling)*  
