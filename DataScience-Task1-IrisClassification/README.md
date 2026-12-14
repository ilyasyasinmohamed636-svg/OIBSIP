# 🌸 Iris Flower Classification — Oasis Infobyte (OIBSIP)

**Intern:** Ilyas Yasin Mohamed  
**Track:** Data Science  
**Task:** Task 1 — Iris Flower Classification  

---

## 📌 Project Overview
This project builds and evaluates supervised Machine Learning classification models to identify the species of an Iris flower (**Setosa**, **Versicolor**, or **Virginica**) based on four physical measurements: sepal length, sepal width, petal length, and petal width.

---

## 📊 Dataset Information
- **Source:** Built-in Iris dataset via `sklearn.datasets.load_iris()`
- **Dimensions:** 150 samples (rows) × 5 columns (4 numerical features + 1 categorical target)
- **Class Distribution:** Balanced dataset with 50 samples per species (`setosa`, `versicolor`, `virginica`)
- **Data Quality:** 0 missing/null values

---

## 🛠️ Tech Stack
- **Language:** Python 3
- **Libraries:** `pandas`, `numpy`, `scikit-learn`, `matplotlib`, `seaborn`
- **Environment:** Google Colab / Jupyter Notebook

---

## 🔍 Exploratory Data Analysis (EDA) & Key Insights
1. **Distribution & Separability:** Pairplots and box plots revealed that **petal length (cm)** and **petal width (cm)** are the most discriminative features, cleanly separating *Iris-setosa* from the other two species with minimal overlap between *Versicolor* and *Virginica*.
2. **Feature Correlation:** Petal length and petal width exhibit a strong positive correlation (`0.96`), whereas sepal dimensions show higher overlap across species.

---

## 🤖 Model Training & Evaluation Results
The dataset was split using an **80/20 stratified train-test split** (120 training samples, 30 testing samples) with `StandardScaler` applied for distance- and gradient-based algorithms.

| Model | Test Accuracy | Macro Precision | Macro Recall | Macro F1-Score |
| :--- | :---: | :---: | :---: | :---: |
| **Logistic Regression** | **93.33%** | 0.93 | 0.93 | 0.93 |
| **K-Nearest Neighbors (KNN)** | **93.33%** | 0.94 | 0.93 | 0.93 |
| **Random Forest Classifier** | **90.00%** | 0.90 | 0.90 | 0.90 |

### 🏆 Conclusion
- Both **Logistic Regression** and **K-Nearest Neighbors (KNN)** achieved the highest test accuracy of **93.33%**, classifying 100% of *Setosa* samples accurately and outperforming the Random Forest baseline (90.00%).
- **Logistic Regression** is selected as the optimal model for deployment due to its simplicity, high interpretability, and fast inference speed on low-dimensional structured data.

---

## 🚀 How to Run
1. Open `Iris_Flower_Classification.ipynb` in Google Colab or Jupyter Notebook.
2. Ensure the required libraries (`pandas`, `numpy`, `scikit-learn`, `matplotlib`, `seaborn`) are installed.
3. Run all cells sequentially to reproduce the EDA visualizations, model training, and evaluation reports.
