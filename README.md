# 💰 Fintech Customer Lifetime Value Prediction

![Python](https://img.shields.io/badge/Python-3.8%2B-blue)
![TensorFlow](https://img.shields.io/badge/TensorFlow-2.x-orange)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-Latest-yellow)
![Status](https://img.shields.io/badge/Status-Completed-green)

A Deep Learning project to predict the **Lifetime Value (LTV)** of fintech customers with high precision. This project leverages a Feed-Forward Neural Network to analyze customer demographics, transaction history, and behavioral data to forecast financial value.

---

## 📋 Table of Contents
- [Project Overview](#-project-overview)
- [Dataset](#-dataset)
- [Tech Stack](#-tech-stack)
- [Installation & Setup](#-installation--setup)
- [Project Structure](#-project-structure)
- [Model Architecture](#-model-architecture)
- [Results](#-results)


---

## 🔭 Project Overview
Understanding Customer Lifetime Value (CLTV or LTV) is critical for fintech companies to optimize marketing strategies and resource allocation. This project moves beyond traditional statistical methods by implementing a **Deep Learning** approach to capture complex non-linear relationships in customer data.

**Key Objectives:**
* Preprocess and normalize high-variance financial data.
* Build a regression neural network using TensorFlow/Keras.
* Achieve superior predictive accuracy compared to baseline models.

---

## 📊 Dataset
The project uses the **Fintech Customer Lifetime Value Prediction** dataset.
* **Source:** [Kaggle Link](https://www.kaggle.com/code/dogukantabak/fintech-customer-life-time-value-prediction)
* **Size:** 7,000 records.
* **Key Features:**
    * **Demographics:** Age, Location, Income Level.
    * **Financials:** Total Transactions, Avg Transaction Value, Total Spent.
    * **Engagement:** App Usage Frequency, Support Tickets, Days Active.

---

## 🛠 Tech Stack
* **Language:** Python 3.x
* **Deep Learning:** TensorFlow, Keras
* **Data Manipulation:** Pandas, NumPy
* **Preprocessing:** Scikit-Learn (StandardScaler, OneHotEncoder)
* **Visualization:** Matplotlib, Seaborn, Plotly

---

## ⚙️ Installation & Setup

1.  **Clone the Repository**
    ```bash
    git clone [https://github.com/muj951/fintech_ltv_prediction.git](https://github.com/muj951/fintech_ltv_prediction.git)
    cd fintech_ltv_prediction
    ```

2.  **Install Dependencies**
    It is recommended to use a virtual environment.
    ```bash
    pip install pandas numpy matplotlib seaborn tensorflow scikit-learn plotly joblib
    ```

3.  **Data Setup**
    * Create a folder named `data` in the root directory.
    * Download the `digital_wallet_ltv_dataset.csv` and place it inside `data/`.

---

## 📂 Project Structure

```text
fintech_ltv_prediction/
├── data/
│   └── digital_wallet_ltv_dataset.csv       # Raw dataset
│   └── Fintech_LTV_Dataset_Explanation.pdf  # Dataset Values explanation
├── model/
│   ├── ltv_prediction_model.keras           # Saved trained model
│   └── preprocessor.joblib                  # Saved preprocessing pipeline
├── customer_ltv.ipynb                       # Main Jupyter Notebook
├── README.md                                # Project documentation
├── Fintech_Customer_LTV_Prediction.pptx     # Project Presentation
└── pyproject.toml                           # List of dependencies

```

## 🧠 Model Architecture
The solution implements a **Sequential Neural Network** optimized for regression tasks:
1) **Input Layer**: Dynamic input shape based on preprocessed features (One-Hot Encoded & Scaled).
2) **Hidden Layers**:
- Dense Layer (64 neurons, ReLU activation)
- Dense Layer (32 neurons, ReLU activation)
- Dense Layer (16 neurons, ReLU activation)

3) **Output Layer**: Single neuron with Linear activation (for continuous value prediction).
4) **Optimization**:
- Optimizer: Adam
- Loss Function: Mean Squared Error (MSE)
- Callback: Early Stopping (monitors validation loss).

## 🏆 Results
The Deep Learning model achieved exceptional performance, effectively capturing the deterministic relationship between transaction history and LTV.
| Metric | Result | Interpretation |
| :--- | :--- | :--- |
| **$R^2$ Score** | **0.99999** | The model explains nearly 100% of the variance in LTV. |
| **Mean Absolute Error (MAE)** | **~$550** | On an average LTV of \$500,000, the error is negligible (<0.1%). |