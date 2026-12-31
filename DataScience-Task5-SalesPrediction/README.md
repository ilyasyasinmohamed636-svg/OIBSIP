# Sales Prediction using Python (OIBSIP - Data Science Task 5)

This project explores the relationship between advertising spend across different media channels (`TV`, `Radio`, and `Newspaper`) and product `Sales` using the `advertising.csv` dataset in Google Colab.

## Dataset Overview
- **Rows:** 200
- **Columns:** 4 (`TV`, `Radio`, `Newspaper`, `Sales`)
- **Data Types:** All columns are numeric (`float64`)
- **Missing Values:** None (`0` null values across all columns)

### First 5 Rows
| TV | Radio | Newspaper | Sales |
| :---: | :---: | :---: | :---: |
| 230.1 | 37.8 | 69.2 | 22.1 |
| 44.5 | 39.3 | 45.1 | 10.4 |
| 17.2 | 45.9 | 69.3 | 9.3 |
| 151.5 | 41.3 | 58.5 | 18.5 |
| 180.8 | 10.8 | 58.4 | 12.9 |

### Descriptive Statistics
| Metric | TV | Radio | Newspaper | Sales |
| :--- | :---: | :---: | :---: | :---: |
| **Count** | 200.00 | 200.00 | 200.00 | 200.00 |
| **Mean** | 147.04 | 23.26 | 30.55 | 14.02 |
| **Std** | 85.85 | 14.85 | 21.78 | 5.22 |
| **Min** | 0.70 | 0.00 | 0.30 | 1.60 |
| **25%** | 74.38 | 9.98 | 12.75 | 10.38 |
| **50%** | 149.75 | 22.90 | 25.75 | 12.90 |
| **75%** | 218.83 | 36.53 | 45.10 | 17.40 |
| **Max** | 296.40 | 49.60 | 114.00 | 27.00 |

## Exploratory Data Analysis (EDA)
- Checked dataset dimensions, data types, and missing values.
- Generated summary statistics for all features and the target variable (`Sales`).
- Created a **Pairplot** (`1000x1000`) to visualize pairwise relationships and distributions between `TV`, `Radio`, `Newspaper`, and `Sales`.

## Tools & Libraries Used
- Python 3
- Google Colab
- Pandas
- Matplotlib / Seaborn

## How to Run
1. Open the notebook in Google Colab or Jupyter Notebook.
2. Ensure the `advertising.csv` dataset is loaded.
3. Run the cells sequentially to reproduce the data inspection and visualizations.
