# Seasonal Retail Sales Forecasting using SARIMA  
**By:** Divyansh Dwivedi & Padam Singh Meena  

---

# Overview  
This project forecasts **retail sales of “Fancy Beer”** using the **Seasonal ARIMA (SARIMA)** model.  
It identifies trends and seasonality in five years of daily sales data from Mexico City and predicts sales for the next **180 days** to support better retail planning.

---

# Objective  
To build a reliable forecasting model that helps retailers make **data-driven inventory, marketing, and production decisions**.

---

# Workflow  
1. **Data Preprocessing & EDA** – Analyze yearly and monthly sales trends  
2. **Stationarity Testing** – Perform Augmented Dickey-Fuller (ADF) test  
3. **Decomposition** – Separate trend, seasonal, and residual components  
4. **Model Training** – Build **SARIMA (1,1,1)(1,1,1,12)** using `statsmodels`  
5. **Forecasting** – Generate 180-day forecast with confidence intervals  
6. **Visualization** – Compare actual vs predicted sales  

---

# Tech Stack  
- **Python**  
- **Libraries:** Pandas, NumPy, Matplotlib, Seaborn, Statsmodels  
- **Model:** Seasonal ARIMA (SARIMA)

---

# Results  
- Clear yearly growth trend  
- Distinct monthly seasonal patterns  
- SARIMA predictions closely match actual sales  
- Narrow confidence intervals → high model stability  

---

# Dataset  
- **File:** Forecasting_case_study.csv  
- **Records:** ~913,000  
- **Columns:** Date, Store City, Product Name, Sales  
- **Source:** Retail sales of *Fancy Beer* in Mexico City  

---

# Conclusion  
SARIMA efficiently captures both **trend** and **seasonality**, making it a reliable model for retail sales forecasting and decision-making.
