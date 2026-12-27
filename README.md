# Breast-Cancer-Classification-using-logistic-regression
Breast cancer prediction (benign vs. malignant) using Logistic Regression with Python &amp; Scikit-learn.
# Breast Cancer Classification using Logistic Regression

A beginner-friendly binary classification project that predicts whether a breast tumor is **malignant (1)** or **benign (0)** using cell nucleus measurements from the Breast Cancer Wisconsin dataset.

> **Disclaimer:** This project is for **educational and portfolio purposes only**. It is not intended for real-world clinical or medical diagnosis.

---

## Project Overview

The workflow covers the standard end-to-end supervised machine learning pipeline:
1. **Data Exploration & Cleaning:** Inspected missing values (`Unnamed: 32`) and dropped non-informative columns (`id`, `Unnamed: 32`).
2. **Target Encoding:** Converted the `diagnosis` column (`M` → `1`, `B` → `0`).
3. **Feature Scaling:** Standardized numerical features using `StandardScaler`.
4. **Train/Test Split:** Split the dataset into **70% training** and **30% testing** (`random_state=42`).
5. **Model Training:** Trained a **Logistic Regression** model using `scikit-learn`.
6. **Evaluation:** Evaluated performance using **Accuracy Score** and **Classification Report** (Precision, Recall, F1-Score).

---

## Results

On the test set (30% split):
- **Accuracy:** ~98%
---

## Dataset

The dataset is publicly available on Kaggle:
- [Breast Cancer Wisconsin (Diagnostic) Data Set](https://www.kaggle.com/datasets/uciml/breast-cancer-wisconsin-data)

Download the CSV file and place it in the project directory (or update the file path in the notebook before running).

---

## Tech Stack

- **Language:** Python
- **Libraries:** Pandas, Seaborn, Scikit-learn
- **Environment:** Jupyter Notebook

---

## How to Run

1. Clone the repository:
   ```bash
   git clone [https://github.com/YOUR_USERNAME/breast-cancer-logistic-regression.git](https://github.com/YOUR_USERNAME/breast-cancer-logistic-regression.git)
   cd breast-cancer-logistic-regression
