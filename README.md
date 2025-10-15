# Flipkart Laptop Price Prediction

Predict laptop prices using scraped Flipkart data with machine learning.

## Overview
This project scrapes laptop data from Flipkart and builds a machine learning model to predict laptop prices based on features like brand, processor, display, RAM, storage, etc. The model uses **XGBoost Regressor** for high accuracy.

---

## Features
- Laptop Name, Brand, Processor, RAM, Storage, Display Size, Operating System, etc.
- Automatic handling of categorical features using **OneHotEncoder**.
- Missing value imputation and scaling for numeric features.
- Price prediction saved to `Output.csv`.

---

## Tools & Technologies
- **Programming Language:** Python
- **Libraries:** Pandas, NumPy, Scikit-learn, XGBoost, Joblib
- **Data Handling:** CSV files for input and output
- **Version Control:** Git & GitHub

---

## Installation
1. Clone the repository:
```bash
git clone https://github.com/username/flipkart-laptop-price-prediction.git
