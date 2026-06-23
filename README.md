# 🩺 Diabetes Prediction using Artificial Neural Networks (ANN)

## 📌 Project Overview

This project predicts whether a patient is diabetic or non-diabetic using an Artificial Neural Network (ANN). The model is trained on the Pima Indians Diabetes Dataset and utilizes various health-related attributes to classify patients accurately.

---

## 🎯 Objective

To build and evaluate an Artificial Neural Network capable of predicting diabetes based on diagnostic measurements.

Target Classes:

* 0 → Non-Diabetic
* 1 → Diabetic

---

## 📊 Dataset Information

Dataset: Pima Indians Diabetes Dataset

Number of Samples: 768

Number of Features: 8

Features:

* Pregnancies
* Glucose
* BloodPressure
* SkinThickness
* Insulin
* BMI
* DiabetesPedigreeFunction
* Age

Target Variable:

* Outcome

---

## 🔎 Exploratory Data Analysis (EDA)

Performed EDA steps:

* Dataset Inspection
* Missing Value Analysis
* Handling Invalid Zero Values
* Duplicate Detection
* Statistical Summary
* Histograms
* Correlation Heatmap
* Boxplots
* Target Class Distribution

---

## 🧠 Artificial Neural Network Architecture

Model Architecture:

Input Layer (8 Features)

↓

Dense Layer (64 Neurons, ReLU)

↓

Dense Layer (32 Neurons, ReLU)

↓

Dense Layer (1 Neuron, Sigmoid)

---

### Compilation

Optimizer:

* Adam

Loss Function:

* Binary Crossentropy

Evaluation Metric:

* Accuracy

---

## 📈 Model Evaluation

Evaluation Metrics:

* Accuracy
* Classification Report
* Confusion Matrix
* Loss Curve
* Accuracy Curve

Expected Accuracy:

Approximately 78% – 85%

---

## 🛠 Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-Learn
* TensorFlow
* Keras

---

## 🚀 Installation

```bash
pip install tensorflow
pip install pandas numpy matplotlib seaborn scikit-learn
```

---

## 📁 Project Structure

```text
Diabetes-ANN/

│── notebook.ipynb
│── README.md
 

---

## 🌟 Features

✔ Data Preprocessing

✔ Exploratory Data Analysis

✔ Artificial Neural Network Implementation

✔ Binary Classification

✔ Visualization of Training Performance

✔ Overfitting Detection

---

## 🔮 Future Improvements

* Hyperparameter Tuning
* Dropout Layers
* Batch Normalization
* Streamlit Deployment
* Early Stopping

---

## 👨‍💻 Author

Kuldeep Kirit Prajapati

B.Tech CSE

KPGU, Vadodara

GitHub: https://github.com/kuldeepin3
