# Azure VM Time Series Analysis: Optimizing Cloud Resource Allocation

[![Watch the demo](https://img.youtube.com/vi/39ACc8nZ1_4/maxresdefault.jpg)](https://www.youtube.com/watch?v=39ACc8nZ1_4)

## 1. Executive Summary & Business Impact

**Problem Statement:**  
Cloud providers and enterprises face significant financial losses due to inefficient resource management. Underutilized virtual machines (VMs) waste capital, while overloaded machines risk performance degradation and service failure.

**Value Proposition:**  
By implementing predictive time-series modeling, organizations can shift from reactive troubleshooting to proactive resource allocation. For a standard 500-VM deployment, forecast-driven optimization is estimated to save approximately **$500,000 annually**.

---

## 2. Solution & Technical Overview

**Methodology:**  
We developed a comprehensive forecasting pipeline to predict CPU utilization by identifying mathematical relationships between current usage and historical patterns. The approach includes:

- **Time Series Diagnostics:**
  - Augmented Dickey-Fuller (ADF) tests for stationarity  
  - Spectral analysis to identify dominant seasonal periods  

- **Statistical Modeling:**
  - Seasonal Naive  
  - Holt-Winters  
  - SARIMA  

- **Advanced Forecasting:**
  - SARIMAX (incorporating exogenous variables)  
  - VAR (for multivariate system dynamics)  

**Tech Stack:**

- **Language:** Python  
- **Modeling:** Statsmodels (SARIMAX, VAR, Holt-Winters), Gradient Boosting  
- **Deployment:** Streamlit (interactive fleet analytics dashboard)  

---

## 3. Data Overview

**Scope:**  
The analysis is based on the Azure Public Dataset, a high-fidelity source of cloud telemetry.

**Scale:**  
- 235GB raw dataset  
- ~2 billion CPU utilization readings  

**Dimension:**  
- 2.6 million virtual machines  
- 30 consecutive days  
- Data recorded every 5 minutes  

---

## 4. Key Business Insights

- **Predictable Patterns:**  
  CPU usage exhibits clear time-series behavior, with spectral analysis revealing a dominant **8-hour seasonal period**.

- **Power of Exogenous Context:**  
  Models incorporating minimum CPU values significantly outperform timeline-only models.

- **Tailored Strategy:**  
  Usage patterns vary across VMs. Individual machines require customized modeling and optimization strategies rather than a one-size-fits-all approach.

---

## 5. Technical Deep Dives

### Statistical Benchmarking
We evaluated **10 distinct modeling approaches** to establish a performance leaderboard.

### Best Model
- **SARIMAX (with `min_cpu` as exogenous variable)**  
- Achieved **RMSE = 0.34**

### Machine Learning vs Statistical Models
- **SARIMAX (RMSE = 0.34)** outperformed  
- **Gradient Boosting (RMSE = 0.57)**  
- Indicates classical time-series methods can outperform ML for structured temporal data

### Residual Diagnostics

- **SARIMAX Validation:**
  - Ljung-Box p-value = **0.927**
  - Residuals are independent (white noise)

- **Error Centering:**
  - Residual distributions sharply centered at zero  
  - Indicates unbiased and highly accurate predictions  

### Multivariate Dynamics

- Implemented **VAR(8)** to model interdependencies between:
  - `avg_cpu`
  - `min_cpu`
  - `max_cpu`  

- Enables **system-wide forecasting** rather than isolated predictions

---

## 6. Recommendations & Future Value

### Strategic Recommendations

- **Proactive Allocation:**  
  Use forecasting models to prevent both underutilization and overload

- **Baseline Estimation:**  
  Leverage minimum CPU metrics from logs to significantly improve forecasting accuracy

### Future Roadmap

- **Real-Time Monitoring:**  
  Expand the Streamlit dashboard for live fleet diagnostics

- **Automated Suitability Testing:**  
  Implement "Gatekeeper" logic to automatically determine forecasting eligibility based on:
  - Stationarity tests  
  - White noise diagnostics  

---

## Team Members

- Ryan Chen  
- Sami  
- Jack  
- Lawrence Lin (Advanced Modeling)
