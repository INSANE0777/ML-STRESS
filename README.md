# Stress Prediction Model

This project implements a **Stress Prediction Model** using **Support
Vector Machine (SVM)** with a pipeline that includes feature scaling.
The model predicts the type of stress based on survey data.

## 📌 Features

-   Preprocesses input data using `StandardScaler`
-   Trains an **SVM classifier (linear kernel)**
-   Saves and loads model with **joblib**
-   Predicts different stress types based on input features

## ⚙️ Installation

Clone this repository and install required dependencies:

``` bash
pip install -r requirements.txt
```

Dependencies include: - scikit-learn - pandas - joblib - numpy


## ✅ Example Outputs

-   **No Stress** → Currently experiencing minimal to no stress\
-   **Academic Stress** → Stress due to academic workload, exams,
    deadlines\
-   **Personal Stress** → Stress from personal life, relationships, or
    family\
-   **Social Stress** → Stress from social interactions or peer pressure

## 📂 Files

-   `stress_model.pkl` → Trained ML model\
-   `stress.ipynb` → File\
-   `Stress_Dataset` → Data\
-   `README.md` → Documentation

## 🧑‍💻 Author

Developed by Afjal Hussein
