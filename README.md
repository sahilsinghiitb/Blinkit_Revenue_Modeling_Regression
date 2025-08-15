# 📊 Predicting Revenue and User Growth for Blinkit using Regression Analysis

**Course Project – SI 422 (Mar ’25 – Apr ’25)**  
**Under the guidance of:** Prof. Monika Bhattacharjee, Department of Mathematics, IIT Bombay

## 🔍 Project Overview

This project focuses on building predictive regression models to estimate:
- Weekly **revenue**
- Weekly **new user registrations**

using multiple datasets from Blinkit, a leading quick commerce platform. The aim is to support business growth decisions by identifying key drivers of revenue and user acquisition.

---

## 🗂️ Datasets Used

The analysis was conducted using multiple datasets from Blinkit's internal operations:
- **Orders Data**: Transaction-level purchase info
- **Inventory Data**: Stock and damage metrics
- **Customer Registrations**
- **Marketing Data**: Impressions, clicks, campaign spending
- **Delivery Performance**: Delays, on-time delivery rates
- **Customer Feedback**

---

## ⚙️ Methodology

### 📈 Revenue Prediction (Regression Model 1)

- **Target Variable**: Weekly Revenue
- **Features**: Past week’s order count, avg order value, UPI share, delivery metrics, unique products stocked, etc.
- **Techniques Used**:
  - Exploratory Data Analysis and lag features
  - **Multiple Linear Regression**
  - **Box-Cox transformation** to normalize skewed response
  - Outlier detection using **PRESS residuals**, **DFFITS**, and **Cook’s D**
  - Feature selection with **Recursive Feature Elimination (RFE)**
  - Model diagnostics via residual analysis and VIF

📌 **Key Results**:
- Achieved **R² = 0.85** on test data
- Significant predictors: `order_count`, `avg_order_value`, `on_time_delivery_rate`, `unique_products_stocked`

---

### 👥 User Growth Prediction (Regression Model 2)

- **Target Variable**: Weekly Newly Registered Users
- **Features**: Impressions, clicks, campaign spends, emails/SMS, ROAS, etc.
- **Challenges**: High **multicollinearity** among marketing predictors

🧪 **Approaches Tried**:
- **OLS Regression** (initial R² ≈ 0.70)
- **Principal Component Analysis (PCA)** – best test R² ≈ 0.74
- **Ridge Regression** – R² ≈ 0.60
- **Lasso Regression** – R² ≈ 0.58

📌 **Insights**:
- PCA outperformed regularized models by reducing dimensionality and eliminating correlated noise

---

## 💡 Business Recommendations

Based on model insights:
- Reduce **delivery delays** via micro-warehouses and gamification
- Improve **on-time rates** to boost customer satisfaction
- Stock a **diverse product range** aligned with regional trends
- Optimize **marketing channels** based on campaign effectiveness

---

## 📚 Tools & Technologies

- Python (NumPy, pandas, scikit-learn, statsmodels)
- Regression Diagnostics: PRESS, Cook’s D, DFBETAS, Box-Cox
- Feature Selection: RFE
- Regularization: Lasso, Ridge
- Dimensionality Reduction: PCA

---

## 👥 Team Members

Sahil Singh, Atharv Koltharkar, Atreyee Roy, Rohan Karmakar, Pritam Naskar, Sourav Ghosh

---
