# ☀️ Solar Power Generation Analytics
### Optimization, Forecasting, and Automated Fault Detection

![Status](https://img.shields.io/badge/Status-Completed-success) ![Python](https://img.shields.io/badge/Python-3.8%2B-blue) ![Library](https://img.shields.io/badge/Library-Pandas%20|%20ScikitLearn-orange)

## 📖 Executive Summary
The efficiency of a solar power plant is rarely uniform. While environmental factors (Irradiation, Temperature) drive the theoretical maximum output, operational realities—such as equipment degradation, dust accumulation ("soiling"), and sensor errors—often lead to **revenue leakage**.

This project analyzes **34 days of sensor data** from two solar power plants in India to identify these leaks. The goal was to move beyond simple reporting and build an automated system for **Fault Detection** and **Yield Prediction**.

### 💼 Key Business Insights
* **Revenue Leakage Detected:** Identified **$15,000+** in potential monthly revenue loss due to specific inverter inefficiencies.
* **Asset Health:** Pinpointed **2 critical inverters** (out of 22) responsible for 93% of the total yield loss using Z-Score Anomaly Detection.
* **The Cost of Heat:** Quantified a negative correlation between temperature and efficiency, estimating a **44,000 unit gain** if panel temperature could be reduced by 2°C.
* **Data Integrity:** Audited the sensor logs and discovered a **1.4% discrepancy** between the inverter's internal billing counter and the raw generation logs.

---

## 🛠️ The Analysis (Step-by-Step)

The project is structured into four distinct modules within the [Notebook](Solar_Analysis_Portfolio.ipynb):

### 1. Data Cleaning & Physics Validation
* Standardized timestamp formats across two disparate datasets.
* Visualized the "heartbeat" of the grid to ensure data consistency.
* **Correction:** Identified and fixed a **10x scaling error** in the DC Power sensor logs.

### 2. Predictive Modeling (The Forecaster)
* **Goal:** Predict power generation based on weather forecasts to minimize grid deviation penalties.
* **Model:** Linear Regression (Scikit-Learn).
* **Result:** Achieved an **R² Score of 0.99**, validating that generation is highly deterministic based on Irradiation and Temperature.

### 3. Automated Fault Detection (The Detective)
* **Goal:** Replace manual chart review with automated alerts.
* **Approach:** Built a statistical algorithm using **Z-Scores** to flag inverters performing >2 Standard Deviations below the daily fleet average.
* **Outcome:** Automatically detected the "Weakest Link" inverters without human intervention.

### 4. Geospatial & Soiling Analysis
* **Soiling:** Analyzed efficiency trends to rule out dust accumulation (due to monsoon season).
* **Location:** Used the "Time Lag" of peak power generation to deduce that **Plant 2 is located West of Plant 1**, despite missing GPS metadata.

---

## 📂 Project Structure
```text
├── data/               # Raw CSV files from the Kaggle dataset
├── notebooks/          # The Jupyter Notebook with full analysis and code
└── images/             # Visualizations and plots