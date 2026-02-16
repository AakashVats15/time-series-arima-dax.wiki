# **📘Introduction to ARIMA**

## **What is ARIMA?**

**ARIMA** stands for **AutoRegressive Integrated Moving Average**, a foundational statistical model for analyzing and forecasting **time‑series data**. It is widely used when the data shows:

- autocorrelation  
- slow‑moving dynamics  
- trends that can be removed through differencing  

ARIMA is a **univariate** model, meaning it works with a single time‑dependent variable.

---

## **The Three Components of ARIMA**

ARIMA models are written as:

```
ARIMA(p, d, q)
```

Where:

| Component | Meaning | Description |
|----------|---------|-------------|
| **p** | AutoRegressive order | How many past values influence the current value |
| **d** | Differencing order | How many times the data is differenced to remove trends |
| **q** | Moving Average order | How many past forecast errors influence the current value |

Example:  
`ARIMA(1,1,1)` means:

- 1 autoregressive term  
- 1 differencing step  
- 1 moving‑average term  

---

## **Why Stationarity Matters**

ARIMA assumes the time series is **stationary**, meaning:

- constant mean  
- constant variance  
- no long‑term trend  
- stable autocorrelation structure  

Most real‑world signals (financial prices, network traffic, sensor data) are **not** stationary in raw form.  
Therefore, preprocessing is essential.

Your codebase handles this through:

- **log‑returns**  
- **differencing**  
- **ADF stationarity testing**  

---

# **What This Repository Implements**

Your project follows a clean, modular ARIMA workflow:

### **1. Data Loading (`data_io.py`)**
- Loads raw DAX price data  
- Saves and loads processed log‑returns  

### **2. Transformations (`transforms.py`)**
- Computes **log‑returns**  
- Applies **differencing**  
- Provides inverse differencing  

### **3. Diagnostics (`diagnostics.py`)**
- **ADF test** for stationarity  
- **ACF/PACF plots** to identify p and q  
- Time‑series visualization  

### **4. Train/Test Splitting (`splits.py`)**
- Chronological split (no leakage)  
- Uses configurable train ratio  

### **5. ARIMA Modeling (`models.py`)**
- Clean wrapper around `statsmodels` ARIMA  
- `.fit()` and `.forecast()`  
- Model summary output  

### **6. Pipeline Runner (`main.py`)**
- Loads data  
- Computes returns  
- Runs diagnostics  
- Fits ARIMA  
- Forecasts  
- Prints evaluation metrics  

This structure mirrors professional time‑series engineering workflows used in finance, telecom, and forecasting systems.

---

# **When to Use ARIMA**

ARIMA is ideal when:

- the data is **univariate**  
- the signal shows **autocorrelation**  
- interpretability matters  
- you need **fast, lightweight forecasting**  

It is widely used in:

- **Finance** (returns modeling, volatility, risk)  
- **Communications** (traffic prediction, signal modeling)  
- **Energy** (load forecasting)  
- **Economics** (macro indicators)  

Pages 2 and 3 explore these domains in detail.

---

# **➡️ Next Pages**

### 👉 [[Page 2 — Why ARIMA is Needed in Finance](https://copilot.microsoft.com/chats/1thVU8GQwfUnVVmHMiH7t#)](#)  
### 👉 [[Page 3 — Why ARIMA is Needed in Communications](https://copilot.microsoft.com/chats/1thVU8GQwfUnVVmHMiH7t#)](#)

