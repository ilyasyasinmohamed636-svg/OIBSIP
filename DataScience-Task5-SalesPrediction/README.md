# 📈 Sales Prediction Using Python — Oasis Infobyte (OIBSIP)

**Intern:** Ilyas Yasin Mohamed  
**Track:** Data Science  
**Task:** Task 5 — Sales Prediction Using Python  

---

## 📌 Project Overview
This project builds and evaluates regression models to predict product sales based on advertising expenditure across three media channels: **TV**, **Radio**, and **Newspaper**.

---

## 📊 Dataset Information
- **Source:** Advertising Dataset (`Advertising.csv`) via Kaggle
- **Features:** `TV`, `Radio`, `Newspaper` (advertising spend)
- **Target Variable:** `Sales` (product sales)
- **Data Quality:** Clean numerical dataset with no missing values

---

## 🛠️ Tech Stack
- **Language:** Python 3
- **Libraries:** `pandas`, `numpy`, `scikit-learn`, `matplotlib`, `seaborn`
- **Environment:** Google Colab / Jupyter Notebook

---

## 🔍 Exploratory Data Analysis (EDA) & Key Insights
1. **Individual Channel Relationships:** Scatter plots with regression lines show a strong linear relationship between **TV** spend and **Sales**, a moderate-to-strong positive relationship with **Radio**, and a very weak relationship with **Newspaper**.
2. **Correlation Analysis:** TV advertising exhibits the highest positive correlation with Sales, followed by Radio, while Newspaper has minimal linear correlation.

---

## 🤖 Model Training & Evaluation Results
The dataset was split into **80% training** and **20% testing** sets. Two regression models were trained and compared using MAE, RMSE, and R² score:

| Model | MAE | RMSE | R² Score |
| :--- | :---: | :---: | :---: |
| **Linear Regression (Baseline)** | [Geli halkan] | [Geli halkan] | [Geli halkan] |
| **Random Forest Regressor** | [Geli halkan] | [Geli halkan] | [Geli halkan] |

### 🏆 Conclusion & Business Recommendations
- **Best Performing Model:** The **Random Forest Regressor** outperformed the Linear Regression baseline by achieving a higher R² score and lower error metrics (MAE/RMSE).
- **Residual Analysis:** The residual plot shows errors scattered around zero without strong systematic bias.
- **Channel Impact:** **TV** and **Radio** advertising drive the vast majority of sales variance, whereas **Newspaper** has negligible impact. Businesses should prioritize advertising budgets toward **TV and Radio** campaigns to maximize return on advertising spend (ROAS).

---

## 🚀 How to Run
1. Open `Sales_Prediction.ipynb` in Google Colab or Jupyter Notebook.
2. Run all cells sequentially to download the dataset, generate EDA visualizations, train the models, and view evaluation metrics.
