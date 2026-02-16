# **📘 ARIMA Limitations and Best Practices**

## **Why Understanding ARIMA’s Limitations Matters**

ARIMA is a powerful and elegant model for time‑series forecasting, but like any model, it has boundaries.  
Knowing these limitations helps you:

- avoid misuse  
- interpret results correctly  
- choose the right model for the right problem  
- design hybrid systems (ARIMA + GARCH, ARIMA + ML, etc.)  

This page outlines the practical constraints of ARIMA and the best practices that ensure reliable, meaningful forecasts.

---

# **Limitations of ARIMA**

## **1. ARIMA Requires Stationarity**

ARIMA assumes:

- constant mean  
- constant variance  
- stable autocorrelation  

Most real‑world signals (financial prices, wireless channels, traffic loads) are **not** stationary in raw form.

This means ARIMA often needs:

- differencing  
- log transforms  
- detrending  
- variance stabilization  

Your codebase handles this through:

- `compute_log_returns()`  
- `difference()`  
- ADF testing  

But the limitation remains:  
**If the series cannot be made stationary, ARIMA will perform poorly.**

---

## **2. ARIMA Is Univariate**

ARIMA models **one variable at a time**.

It cannot directly incorporate:

- exogenous variables  
- multiple correlated signals  
- multivariate dependencies  

For richer models, you need:

- **ARIMAX** (with exogenous inputs)  
- **VAR** (vector autoregression)  
- **State‑space models**  
- **Neural forecasting models**

---

## **3. ARIMA Struggles With Long‑Term Forecasting**

ARIMA excels at **short‑term** predictions.

But for long horizons:

- errors accumulate  
- forecasts revert to the mean  
- uncertainty grows rapidly  

This is especially true in:

- financial markets  
- wireless channels  
- network traffic bursts  

Use ARIMA for **near‑term** forecasting only.

---

## **4. ARIMA Cannot Capture Volatility Clustering**

Financial returns often show:

- volatility clustering  
- fat tails  
- heteroskedasticity  

ARIMA assumes **constant variance**, so it cannot model volatility dynamics.

This is why ARIMA is often paired with:

- **GARCH**  
- **EGARCH**  
- **ARCH**  

Your repo is perfectly structured to add GARCH later.

---

## **5. ARIMA Cannot Handle Structural Breaks**

ARIMA assumes the underlying process is stable.

It struggles with:

- regime shifts  
- sudden market crashes  
- policy changes  
- hardware failures  
- network outages  

When the underlying process changes, ARIMA must be **retrained**.

---

## **6. ARIMA Requires Manual Parameter Selection**

Choosing `(p, d, q)` is not trivial.

It requires:

- ACF/PACF analysis  
- stationarity testing  
- experimentation  

Your codebase supports this through:

- ADF test  
- ACF/PACF plots  
- configurable ARIMA order  

But the limitation remains:  
**ARIMA is not plug‑and‑play.**

---

# **Best Practices for Using ARIMA**

## **1. Always Transform Prices Into Returns**

Raw prices are non‑stationary.  
Log‑returns are much closer to stationary.

Your code uses:

```python
compute_log_returns()
```

This is the correct approach for financial and engineering signals.

---

## **2. Verify Stationarity Before Modeling**

Use:

- ADF test  
- rolling mean/variance  
- differencing  

Your code implements:

```python
adf_test()
difference()
```

This ensures ARIMA assumptions are satisfied.

---

## **3. Use ACF/PACF to Guide Parameter Selection**

ACF → MA(q)  
PACF → AR(p)

Your code generates:

- `plot_acf_pacf()`  
- `plot_series()`  

This is exactly how professionals choose ARIMA orders.

---

## **4. Use Chronological Train/Test Splits**

Never shuffle time‑series data.

Your code uses:

```python
time_series_split()
```

This avoids look‑ahead bias.

---

## **5. Keep Forecast Horizons Short**

ARIMA is best for:

- next‑step forecasting  
- short‑term predictions  
- near‑term signal evolution  

Your code uses:

```python
FORECAST_HORIZON
```

which is configurable.

---

## **6. Inspect Residuals**

Residuals should be:

- white noise  
- uncorrelated  
- zero‑mean  

If not, the model is mis‑specified.

Your architecture makes it easy to add residual diagnostics later.

---

## **7. Combine ARIMA With Other Models When Needed**

Examples:

- ARIMA + GARCH → returns + volatility  
- ARIMA + ML → hybrid forecasting  
- ARIMA + Kalman filters → state‑space tracking  
- ARIMA + beamforming → predictive CSI modeling  

Your modular repo structure supports these extensions naturally.

---

# **How This Relates to Your Codebase**

Your implementation follows best practices:

- **log‑returns** for stationarity  
- **ADF testing** for validation  
- **ACF/PACF** for parameter selection  
- **chronological splitting**  
- **clean ARIMA wrapper**  
- **forecast evaluation**  

This makes your repo a **professional‑grade ARIMA pipeline** suitable for:

- finance  
- communications  
- engineering  
- forecasting research