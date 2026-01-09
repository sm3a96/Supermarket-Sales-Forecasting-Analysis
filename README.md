# Supermarket Sales Forecasting Analysis

## Overview

This repository contains a comprehensive statistical and predictive analysis of supermarket sales data. The project was completed as part of **STAT 51100 (Statistical Methods)** at **Purdue University** and focuses on understanding sales behavior, identifying key revenue drivers, and building predictive and clustering models to support data-driven business decisions.

The analysis combines **exploratory data analysis (EDA)**, **statistical hypothesis testing**, **regression modeling**, **time-series analysis**, and **unsupervised learning (clustering)** to extract actionable insights from transactional retail data.

---

## Project Objectives

The main goals of this project are to:

* Explore relationships between **sales, city, gender, customer type, and product categories**
* Analyze how **sales and quantity change over time** (daily, weekly, monthly)
* Identify **weekday vs weekend purchasing patterns**
* Test whether **sales and quantity differ across gender and city** using statistical tests
* Determine **top-performing products and cities** by revenue and quantity
* Build and evaluate **regression models** to predict daily sales
* Apply **K-means clustering** to segment customers by spending behavior

---

## Dataset Description

* **Observations:** 1,000 transactions
* **Features:** 17 variables
* **Time Period:** January–March 2019

### Key Features

* Transaction details: unit price, quantity, tax, total sales, gross income
* Customer attributes: gender, customer type
* Location attributes: city, branch
* Product attributes: product line
* Temporal attributes: date, time, day of week
* Payment method and customer rating

The dataset was cleaned and validated before analysis to ensure accuracy and consistency.

---

## Methodology

### 1. Exploratory Data Analysis (EDA)

* Sales distribution analysis
* Transaction counts by city, gender, and customer type
* Revenue, quantity, and profit comparisons across branches and product lines
* Visualizations using histograms, bar charts, and interaction plots

### 2. Time-Series Analysis

* Daily, weekly, and monthly aggregation of sales and quantity
* Summary statistics: mean, median, variance, coefficient of variation (CV)
* Trend analysis using Pearson correlation
* Week-over-week (WoW) and month-over-month (MoM) growth

### 3. Statistical Testing

* Independent t-tests (weekday vs weekend, gender comparisons)
* One-way and two-way ANOVA (Gender × City)
* Chi-square and binomial tests for distribution balance

### 4. Regression Modeling

* Multiple linear regression with 9 predictors
* Performance evaluation using RMSE, MAE, and R²
* 5-fold cross-validation to assess generalization
* Model diagnostics (normality, autocorrelation)

### 5. Clustering Analysis

* K-means clustering with standardized features
* Optimal cluster selection using the elbow method
* Identification of **low**, **medium**, and **high spender** segments

---

## Key Findings

* **Sales drivers:** Quantity and unit price are the strongest predictors of total sales
* **Gender & city:** No significant differences in total sales; females purchase slightly more items
* **Products:** Food & Beverages generate the highest revenue; Electronic Accessories sell the most units
* **Time patterns:** No significant weekday–weekend sales difference
* **Regression performance:** R² ≈ 0.89 with strong cross-validation stability
* **Clustering:** Clear segmentation into low, medium, and high spending customer groups

These results provide insights for **pricing strategy**, **inventory planning**, and **targeted marketing**.


---

## Technologies Used

* Python (NumPy, Pandas, Matplotlib, Seaborn)
* Scikit-learn
* SciPy / Statsmodels
* Jupyter Notebook


---

## Academic Context

* **Course:** STAT 51100 – Statistical Methods
* **Institution:** Purdue University

This project is intended for **educational and research purposes**.

---

## Author

**Ismail Bibers**
PhD Student – Computer & Information Technology 
Purdue University

---

## License

This project is shared for academic and educational use. Please cite appropriately if used or referenced.
