# 🦠 COVID-19 Data Analysis, Machine Learning & NLP Project

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.9+-blue.svg" />
  <img src="https://img.shields.io/badge/Status-Completed-success.svg" />
  <img src="https://img.shields.io/badge/ML-Random%20Forest-green.svg" />
  <img src="https://img.shields.io/badge/NLP-TF--IDF-orange.svg" />
  <img src="https://img.shields.io/badge/Dataset-1M%2B%20Records-red.svg" />
</p>

---

## 📌 Project Overview

This project performs an **end-to-end data analysis and predictive modeling** on a large COVID-19 dataset to identify key factors affecting patient mortality.

🔍 The project covers:

* Data Cleaning & Preprocessing
* Exploratory Data Analysis (EDA)
* Machine Learning Modeling
* NLP-based Experimental Approach

---

## 📊 Sample Visualizations

> *(Add your screenshots here after running notebook)*

<p align="center">
  <img src="images/age_distribution.png" width="400"/>
  <img src="images/death_by_age.png" width="400"/>
</p>

<p align="center">
  <img src="images/feature_importance.png" width="500"/>
</p>

---

## 📂 Dataset

* 📦 Size: **1M+ records**
* 📑 Features:

  * Demographics (Age, Sex)
  * Comorbidities (Diabetes, Hypertension, etc.)
  * Clinical indicators (ICU, Pneumonia, Intubation)

🎯 Target Variable:

* `DEATH` → 0 (Survived), 1 (Died)

---

## 🧹 Data Preprocessing

* Converted `DATE_DIED` → binary target (`DEATH`)
* Handled invalid values (`97, 98, 99`)
* Removed missing entries
* Feature engineering:

  * Age groups
  * Risk Score (comorbidity count)

---

## 📊 Exploratory Data Analysis

### 🔑 Key Insights

* 📈 Mortality increases sharply with age
* 🩺 Diabetes & hypertension significantly increase risk
* 🏥 ICU admission correlates with severe outcomes
* ⚠️ Multiple comorbidities → higher death probability

---

## 🤖 Machine Learning Models

| Model               | Description              |
| ------------------- | ------------------------ |
| Logistic Regression | Baseline model           |
| Decision Tree       | Rule-based model         |
| Random Forest       | 🌟 Best performing model |

---

## 📊 Model Evaluation

Metrics used:

* Accuracy
* Confusion Matrix
* Classification Report

📌 **Best Model:** Random Forest
📈 Handles non-linearity and feature interactions effectively

---

## ⭐ Feature Importance

Top predictors of mortality:

* AGE
* PNEUMONIA
* ICU
* INTUBED
* DIABETES

---

## 🔥 NLP Extension

Although the dataset is structured, an NLP pipeline was implemented.

### 📝 Approach:

* Converted rows → text descriptions
* Applied TF-IDF vectorization
* Trained Logistic Regression

📌 Insight:

> NLP works, but performs worse than structured ML models due to loss of numerical precision.

---

## 🧠 Conclusion

* Age is the **strongest predictor** of COVID-19 mortality
* Comorbidities significantly impact outcomes
* Severity indicators (ICU, pneumonia) are critical
* Random Forest provides the best performance
* NLP is an interesting extension but not optimal here

---

## 🚀 Tech Stack

* 🐍 Python
* 📊 Pandas, NumPy
* 📈 Matplotlib
* 🤖 Scikit-learn

---

## 📁 Project Structure

```
├── data/
│   └── Covid Data.csv
├── notebook/
│   └── covid_analysis.ipynb
├── images/
│   └── (plots & charts)
├── README.md
```

---

## ▶️ How to Run

```bash
# Clone repo
git clone https://github.com/your-username/covid-ml-project.git

# Install dependencies
pip install -r requirements.txt

# Run notebook
jupyter notebook
```

---

## 📌 Future Improvements

* Hyperparameter tuning
* Handle class imbalance (SMOTE)
* Deploy model (Streamlit / Flask)
* Try advanced models (XGBoost, LightGBM)

---

## 👨‍💻 Author

**Dr. MD Saquib Ali**

---

## ⭐ If you found this useful


