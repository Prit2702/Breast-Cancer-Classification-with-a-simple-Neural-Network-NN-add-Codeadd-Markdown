
# 🩺 Breast Cancer Classification with Neural Network

![Python](https://img.shields.io/badge/Python-3.10+-blue?logo=python\&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-2.x-orange?logo=tensorflow)
![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-green?logo=scikit-learn)
![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)

This project demonstrates **breast cancer classification** using a simple **neural network (NN)** built with **TensorFlow/Keras** on the **Breast Cancer Wisconsin (Diagnostic) dataset** from scikit-learn.

## 🚀 Features

* 📊 Data loading, preprocessing, and standardization
* 🔎 Exploratory data analysis & visualization
* 🧠 Neural network model building & training
* 📈 Model evaluation with accuracy/loss visualization
* 🔮 Predictive system for classifying new input data


## ⚙️ Requirements

Install dependencies using:

```bash
pip install -r requirements.txt

**Dependencies**

* Python 3.10+
* numpy, pandas, matplotlib
* scikit-learn
* tensorflow

---

## 📂 Usage

1. Open the notebook:

   ```bash
   jupyter notebook dl-project-1-breast-cancer-classification-with-nn.ipynb
   ```
2. Run cells to:

   * Preprocess data
   * Train the NN model
   * Evaluate performance
3. Use the predictive system at the end of the notebook to classify new data.

---

## 📊 Dataset

* **Instances:** 569
* **Features:** 30 numeric features
* **Target:** Malignant (0) or Benign (1)

Reference: [Breast Cancer Wisconsin (Diagnostic) Dataset](https://scikit-learn.org/stable/modules/generated/sklearn.datasets.load_breast_cancer.html)

---

## 🧠 Model Architecture

* Input Layer → 30 features
* Hidden Layer → 20 neurons, ReLU activation
* Output Layer → 2 neurons, Sigmoid activation
* **Loss:** Sparse categorical crossentropy
* **Optimizer:** Adam

---

## ✅ Results

* Achieved **>93% test accuracy** consistently
* Accuracy/Loss curves for training & validation provided
* Robust predictive system for new inputs

---

## 📜 License

This project is licensed under the MIT License.

