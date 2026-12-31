# Unemployment Analysis with Python (OIBSIP - Data Science Task 2)

This project analyzes the unemployment rate in India, with a focus on the sharp spike during the COVID-19 lockdown period, using Python in Google Colab.

## Objective
- Perform data cleaning and exploratory data analysis (EDA) on the unemployment dataset.
- Visualize unemployment trends over time across different states and regions.
- Examine correlations between unemployment rate, estimated employment, and labor participation rate.

## Dataset Overview
- **Source:** `Unemployment_Rate_upto_11_2020.csv`
- **Key Features:** `Region`, `Date`, `Estimated Unemployment Rate (%)`, `Estimated Employed`, `Estimated Labour Participation Rate (%)`

## Key Steps & Visualizations
1. **Data Cleaning:** Stripped whitespace from column headers, handled missing values, and converted `Date` to `datetime` format.
2. **Distribution Plot:** Histogram with KDE showing the distribution of unemployment rates across regions.
3. **Correlation Heatmap:** Measured relationships among numeric employment metrics.
4. **Regional Comparison:** Bar chart ranking states/regions by average unemployment rate.
5. **Time-Series Analysis:** Line plot highlighting the unemployment rate trend over time in 2020.

## Tools & Libraries Used
- Python 3
- Google Colab
- Pandas & NumPy
- Matplotlib & Seaborn

## How to Run
1. Open the notebook in Google Colab or Jupyter Notebook.
2. Ensure the `Unemployment_Rate_upto_11_2020.csv` dataset is loaded.
3. Run the cells sequentially to reproduce the data inspection and visualizations.
