<div align="center">

# 💜 Customer Churn Prediction System

### Turning Customer Data into Predictive Insights

A machine learning project that explores customer behaviour and predicts whether a telecom customer is likely to leave a service.

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Scikit--learn](https://img.shields.io/badge/Scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-6E4C9A?style=for-the-badge)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)

<br>

| 👥 Customers | 🧩 Input Features | 🤖 ML Models |
|:---:|:---:|:---:|
| **7,043** | **19** | **02** |

**Dataset:** IBM Telco Customer Churn

</div>

---

## 📑 Table of Contents

1. [Project Overview](#-01-project-overview)
2. [Dataset Intelligence](#-02-dataset-intelligence)
3. [Machine Learning Workflow](#-03-machine-learning-workflow)
4. [Model Lab](#-04-model-lab)
5. [Technical Tools & Their Applications](#-05-technical-tools--their-applications)
6. [Real-World Applications](#-06-real-world-applications)
7. [Project Structure & Visual Results](#-07-project-structure--visual-results)
8. [Project Conclusion](#-08-project-conclusion)
9. [Author & Connect](#-09-author--connect)

---

## 💜 01 / Project Overview

### CUSTOMER CHURN PREDICTION SYSTEM

Customer churn occurs when customers stop using a company's products or services. Predicting churn helps businesses understand customer behaviour and identify customers who may be at risk of leaving.

This project uses the **IBM Telco Customer Churn dataset** to explore customer information, prepare data, train machine learning models, and compare their predictive performance.

### 🎯 Project Objectives

- Understand customer behaviour through Exploratory Data Analysis (EDA).
- Identify patterns and factors associated with customer churn.
- Prepare numerical and categorical data for machine learning.
- Address class imbalance in the training data using SMOTE.
- Train and compare Random Forest and XGBoost classifiers.
- Evaluate model performance using classification metrics and visualizations.

### 🔄 Project at a Glance

**📥 Data → 🧽 Data Cleaning → ⚖️ SMOTE → 🤖 Model Training → 📊 Evaluation**

### 🧠 Models Used

- Random Forest Classifier
- XGBoost Classifier

---

## 📊 02 / Dataset Intelligence

### UNDERSTANDING THE CUSTOMER DATA

The project uses the **IBM Telco Customer Churn dataset**, which contains customer demographic, service, account, and billing information.

| Dataset Detail | Description |
|---|---|
| Dataset | IBM Telco Customer Churn |
| Records | 7,043 customers |
| Input features | 19 |
| Target variable | `Churn` |
| Problem type | Binary Classification |

### 🗂️ Feature Categories

| Category | Example Features |
|---|---|
| Demographics | `gender`, `SeniorCitizen`, `Partner`, `Dependents` |
| Services | `PhoneService`, `MultipleLines`, `InternetService`, `OnlineSecurity`, `OnlineBackup`, `DeviceProtection`, `TechSupport`, `StreamingTV`, `StreamingMovies` |
| Account & Billing | `Contract`, `PaperlessBilling`, `PaymentMethod`, `tenure`, `MonthlyCharges`, `TotalCharges` |

### 🎯 Target Variable: `Churn`

The target column identifies whether a customer has left the service.

| Value | Meaning |
|---|---|
| `0` | No — Customer stays |
| `1` | Yes — Customer leaves |

---

## ⚙️ 03 / Machine Learning Workflow

### FROM RAW DATA TO CHURN PREDICTION

The project follows a structured machine learning workflow:

```mermaid
flowchart TD
    A["📥 Load IBM Telco Dataset"] --> B["🧽 Data Cleaning"]
    B --> C["🔀 Stratified Train-Test Split"]
    C --> D["⚙️ Preprocessing"]
    D --> E["⚖️ Apply SMOTE to Training Data"]
    E --> F["🤖 Train Random Forest"]
    E --> G["🚀 Train XGBoost"]
    F --> H["📊 Evaluate Models"]
    G --> H
    H --> I["🎯 Compare Churn Predictions"]
```

### Workflow Details

1. **Data Collection** — Load the IBM Telco Customer Churn CSV dataset.
2. **Data Cleaning** — Remove the `customerID` column, convert `TotalCharges` to numeric format, and handle missing values.
3. **Data Splitting** — Divide the data into stratified training and testing sets.
4. **Preprocessing** — Scale numerical features and encode categorical features using a preprocessing pipeline.
5. **SMOTE Balancing** — Apply SMOTE to the training data to address class imbalance.
6. **Model Training** — Train Random Forest and XGBoost classifiers.
7. **Model Evaluation** — Compare model performance using ROC-AUC, confusion matrices, and cross-validation.
8. **Churn Prediction** — Use the trained classifiers to predict whether customers are likely to stay or leave.

---

## 🤖 04 / Model Lab

### TWO MODELS. ONE GOAL.

This project uses two tree-based ensemble learning algorithms for binary classification.

<table>
<tr>
<td width="50%" valign="top">

### 🌳 Random Forest

Random Forest combines predictions from multiple decision trees to produce a final prediction.

**Key idea:** Ensemble learning

**In this project:** Used to classify customers as likely to stay or churn.

</td>
<td width="50%" valign="top">

### ⚡ XGBoost

XGBoost builds decision trees sequentially, with later trees learning from errors made by earlier trees.

**Key idea:** Gradient boosting

**In this project:** Used as a second classifier for churn prediction and model comparison.

</td>
</tr>
</table>

### How They Work

**Random Forest:** Multiple decision trees contribute to a combined prediction.

**XGBoost:** Trees are built sequentially, with each stage improving on earlier errors.

### 🎯 Prediction Classes

| Class | Prediction |
|---|---|
| `0` | Customer stays |
| `1` | Customer leaves |

Both models are evaluated to compare their ability to identify customers who may churn.

---

## 🧰 05 / Technical Tools & Their Applications

### 05 / TECHNOLOGY STACK

# TOOLS THAT POWER THE PROJECT

Every tool has a specific role in transforming raw customer data into churn predictions.

### 💻 Programming & Data Handling

| Tool | Application |
|---|---|
| 🐍 **Python** | Main programming language for the complete ML workflow. |
| 🐼 **Pandas** | Load CSV data, clean records and manipulate DataFrames. |
| 🔢 **NumPy** | Numerical operations and array-based data handling. |
| 📓 **Jupyter** | Write, execute and document the project in notebook cells. |

### 📈 Data Visualization

| Tool | Application |
|---|---|
| **Matplotlib** | Create ROC curves and model comparison charts. |
| **Seaborn** | Create count plots, box plots, heatmaps and feature-importance charts. |

### 🧠 Machine Learning & Data Balancing

#### Scikit-learn

Split data, scale numerical features, encode categorical features, train Random Forest and evaluate model performance.

- `StandardScaler`
- `OneHotEncoder`
- `ColumnTransformer`
- `RandomForestClassifier`
- `train_test_split`
- ROC-AUC
- Confusion Matrix

#### XGBoost

Train the XGBoost classification model and generate churn predictions.

#### Imbalanced-learn

Apply SMOTE to balance the training dataset.

---

## 🌍 06 / Real-World Applications

### WHERE CAN THIS PROJECT BE USED?

Customer churn prediction can support businesses that want to understand customer behaviour and identify possible customer loss.

| Industry | Potential Application |
|---|---|
| 📡 **Telecommunication** | Identify subscribers likely to cancel mobile or internet plans. |
| 🛒 **E-commerce** | Identify customers who may stop purchasing from an online store. |
| 💳 **Banking & Finance** | Identify customers at risk of closing accounts or switching providers. |
| ▶️ **Subscription Services** | Predict subscribers who may cancel streaming or membership plans. |

### 💡 Business Value

- **Identify churn risk:** Find customers who may be likely to leave.
- **Support retention strategies:** Help businesses plan targeted customer-retention activities.
- **Improve decision-making:** Use customer data and predictive insights to support business decisions.

*These are potential applications of churn prediction; this project is an academic machine learning implementation, not a deployed business system.*

---

## 🗂️ 07 / Project Structure & Visual Results

### INSIDE THE PROJECT

The repository keeps the notebook, dataset, documentation, and exported visual results organized in one place.

```text
Predictive_Customer_Churn_Classifier/
│
├── Customer_Churn_Prediction.ipynb
├── Telco-Customer-Churn.csv
├── README.md
│
└── results/
    ├── EDA/
    │   ├── churn_distribution.png
    │   ├── churn_by_gender.png
    │   ├── churn_by_contract.png
    │   ├── monthly_charges_vs_churn.png
    │   └── tenure_vs_churn.png
    │
    ├── SMOTE_Analysis/
    │   ├── before_smote.png
    │   └── after_smote.png
    │
    ├── Model_Evaluation/
    │   ├── roc_curve.png
    │   ├── random_forest_confusion_matrix.png
    │   └── xgboost_confusion_matrix.png
    │
    ├── Feature_Importance/
    │   ├── random_forest_feature_importance.png
    │   └── xgboost_feature_importance.png
    │
    └── Model_Comparison/
        └── model_comparison.png
```

### 📊 Visual Results from the Notebook

The following image references are intended for the original charts exported from the Jupyter Notebook. Add the corresponding image files to the `results/` folders using these filenames.

#### 1. Exploratory Data Analysis

**Customer Churn Distribution**
<img width="805" height="555" alt="image" src="https://github.com/user-attachments/assets/332575ff-e6a7-4520-9057-e4625880c65d" />


**Customer Churn by Gender**

<img width="767" height="540" alt="image" src="https://github.com/user-attachments/assets/651dcd5a-64ec-449f-8d63-ba929eca77a9" />


**Customer Churn by Contract Type**

<img width="886" height="552" alt="image" src="https://github.com/user-attachments/assets/001f877e-1ec5-46cc-8633-25569f9b4e4e" />


**Monthly Charges vs Customer Churn**

<img width="855" height="547" alt="image" src="https://github.com/user-attachments/assets/423ee6a7-2ec0-438e-84b2-5059c006884b" />


**Customer Tenure vs Churn**

<img width="862" height="542" alt="image" src="https://github.com/user-attachments/assets/7777ab03-f8a8-4f80-9803-0100df164e6b" />


#### 2. SMOTE Analysis

**Class Distribution Before SMOTE**

<img width="715" height="522" alt="image" src="https://github.com/user-attachments/assets/4be7058a-63d7-4889-8999-6464dbc172e5" />


**Class Distribution After SMOTE**

<img width="720" height="531" alt="image" src="https://github.com/user-attachments/assets/b1bfca37-1efa-40e8-96fa-81fb39645b2f" />


#### 3. Model Evaluation

**ROC Curve — Random Forest vs XGBoost**

<img width="937" height="651" alt="image" src="https://github.com/user-attachments/assets/20a11f68-6d3e-4ee2-8603-4a8713bbce4c" />


**Random Forest Confusion Matrix**

<img width="637" height="552" alt="image" src="https://github.com/user-attachments/assets/c1252d1e-a0ef-4934-8b50-21a564cbab56" />


**XGBoost Confusion Matrix**

<img width="632" height="547" alt="image" src="https://github.com/user-attachments/assets/4aa433ce-d94a-4f80-be28-537fa976192e" />


#### 4. Feature Importance

**Random Forest — Top 10 Features**

<img width="1327" height="646" alt="image" src="https://github.com/user-attachments/assets/5e376970-a0a3-414c-a84c-54f47297e021" />


**XGBoost — Top 10 Features**

<img width="1330" height="622" alt="image" src="https://github.com/user-attachments/assets/8d324752-e0f2-405d-b22d-ac60e65da8ac" />


#### 5. Model Comparison

**Random Forest vs XGBoost**

<img width="940" height="550" alt="image" src="https://github.com/user-attachments/assets/b4e3a47c-0099-4e77-aa33-dacdb031504e" />


---

## 💜 08 / Project Conclusion

### TURNING DATA INTO DECISIONS

This Customer Churn Prediction project demonstrates how machine learning can be used to explore customer behaviour and predict potential churn.

### What This Project Demonstrates

- Data cleaning and exploratory data analysis.
- Feature preprocessing and class balancing using SMOTE.
- Training Random Forest and XGBoost classifiers.
- Evaluating models through multiple performance metrics.
- Understanding important factors associated with customer churn.

### The Bigger Picture

Predictive analytics can help businesses identify customers at risk of leaving and make informed decisions about customer-retention strategies.

<div align="center">

### DATA → INSIGHTS → PREDICTIONS → ACTION

</div>

---
<div align="center">
## 👩‍💻 09 / Author & Connect

### LET'S CONNECT!

Designed and developed with curiosity, learning, and a passion for data science.

**Hiteshri Gondane**  
B.Tech Student | Aspiring Data Scientist

| Platform |
|---|
[<img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub">](https://github.com/HiteshriGondane)
&nbsp;&nbsp;
[<img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn">](https://www.linkedin.com/in/hiteshri-gondane-330a06342/)
<div align="center">

### 💜 THANK YOU FOR VISITING!

**Keep learning. Keep building. Keep growing.**

</div>
