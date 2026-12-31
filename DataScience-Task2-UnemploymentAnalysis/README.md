# Task 2: Unemployment Analysis with Python

## Project Overview
This project analyzes unemployment rate data in India during the year 2020 (covering the COVID-19 lockdown period) using Python. The objective is to clean the dataset, explore summary statistics, and visualize trends, distributions, and regional disparities in unemployment rates.

This task is completed as part of the **Oasis Infobyte Data Science Internship (OIBSIP)**.

## Dataset Information
- **Source:** [Unemployment in India Dataset (GitHub Raw CSV)](https://raw.githubusercontent.com/amankharwal/Website-data/master/unemployment.csv)
- **Shape:** 267 rows and 9 columns
- **Time Period:** January 31, 2020 – October 31, 2020 (Monthly frequency)
- **Missing Values:** 0 (Complete dataset)
- **Columns:**
  - `Region` (State/Union Territory)
  - `Date`
  - `Frequency`
  - `Estimated Unemployment Rate (%)`
  - `Estimated Employed`
  - `Estimated Labour Participation Rate (%)`
  - `Region.1` (Geographical Zone: North, South, East, West, Northeast)
  - `longitude`
  - `latitude`

## Technologies & Libraries Used
- **Python 3** (Google Colab)
- **Pandas** – Data loading, cleaning, and manipulation
- **NumPy** – Numerical operations
- **Matplotlib & Seaborn** – Data visualization

## Key Statistical Findings
Based on the exploratory data analysis (EDA) of the 267 records:
- **Estimated Unemployment Rate (%):**
  - **Mean:** 12.24%
  - **Median (50%):** 9.65%
  - **Minimum:** 0.50%
  - **Maximum:** 75.85%
  - **Standard Deviation:** 10.80%
- **Estimated Employed:**
  - **Mean:** 13,962,110
  - **Min / Max:** 117,542 – 59,433,760
- **Estimated Labour Participation Rate (%):**
  - **Mean:** 41.68%
  - **Min / Max:** 16.77% – 69.69%

## Visualizations Generated
1. **Distribution of Estimated Unemployment Rate (%) by Region:** A histogram with a KDE curve showing how unemployment rates are distributed across different states/regions.
2. **Correlation Heatmap:** Displays the correlation coefficients between numerical features (`Unemployment Rate`, `Estimated Employed`, `Labour Participation Rate`, `longitude`, and `latitude`).
3. **Average Unemployment Rate (%) by State/Region:** A horizontal bar plot ranking states/regions from highest to lowest average unemployment rate.
4. **Unemployment Rate Trend Over Time (2020):** A line chart illustrating the monthly average unemployment rate trend across 2020, highlighting the sharp spike during the COVID-19 lockdown period.

## Files in This Repository
- `Unemployment_Analysis.ipynb` – Google Colab notebook containing the full Python code, outputs, and visualizations.
- `README.md` – Project documentation and summary of findings.

## How to Run
1. Open `Unemployment_Analysis.ipynb` in **Google Colab** or **Jupyter Notebook**.
2. Ensure the required libraries (`pandas`, `numpy`, `matplotlib`, `seaborn`) are installed.
3. Run the code cell to load the dataset directly from the URL and generate all statistics and plots.
