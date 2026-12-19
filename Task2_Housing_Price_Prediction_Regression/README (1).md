<div align="center">

# 🏡 California Housing Price Prediction

### A Machine Learning comparison of OLS, Ridge (L2) & Lasso (L1) Regression

![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-Regression-F7931E?logo=scikitlearn&logoColor=white)
![Jupyter](https://img.shields.io/badge/Notebook-Jupyter-F37626?logo=jupyter&logoColor=white)
![Project](https://img.shields.io/badge/Project-Completed-2EA44F)

**Predict median California house values. Compare regularization methods. Understand the errors.**

[ 📓 Open Notebook ](#-run-the-project) · [ 📊 Model Results ](#-the-results) · [ 🔍 Workflow ](#-project-workflow)

</div>

---

## ✨ At a glance

<table>
<tr>
<td align="center" width="25%">

### 20,640
**Housing records**

</td>
<td align="center" width="25%">

### 13
**Columns after feature engineering**

</td>
<td align="center" width="25%">

### 3
**Regression models**

</td>
<td align="center" width="25%">

### 5-fold
**Cross-validation**

</td>
</tr>
</table>

> **Project goal:** Predict `median_house_value` from California housing characteristics and compare Ordinary Least Squares, Ridge and Lasso regression using RMSE, MAE and R².

## 🏆 The results

<div align="center">

| 🥇 Best model | Test RMSE | Test MAE | Test R² |
|:---:|---:|---:|---:|
| **Lasso Tuned** | **72,522.08** | **50,832.25** | **0.598640** |

</div>

### Compare all models

| Model | RMSE ↓ | MAE ↓ | R² ↑ |
|---|---:|---:|---:|
| OLS | 72,668.54 | 50,888.66 | 0.597018 |
| Ridge Tuned (α = 10) | 72,647.55 | 50,885.56 | 0.597250 |
| **Lasso Tuned (α = 100)** | **72,522.08** | **50,832.25** | **0.598640** |

<details>
<summary><b>💡 What do these scores mean?</b> — Expand</summary>

- **RMSE** measures prediction error and penalizes larger errors more strongly. Lower is better.
- **MAE** is the average absolute prediction error, in the dataset's house-value units. Lower is better.
- **R²** measures the proportion of target variance explained by the model. Higher is better.

Lasso Tuned achieved the lowest test RMSE and MAE and the highest test R² among the three evaluated models. Its test R² of 0.598640 means the model explains about **59.86%** of the variation in the test-set house values.

</details>

## 🧭 Project workflow

```mermaid
flowchart TD
    A["🏠 California Housing CSV"] --> B["Explore & inspect data"]
    B --> C["Median imputation"]
    C --> D["Create 3 engineered features"]
    D --> E["One-hot encode ocean_proximity"]
    E --> F["VIF multicollinearity analysis"]
    F --> G["80/20 train-test split"]
    G --> H["Standardize features"]
    H --> I["OLS baseline"]
    H --> J["Ridge + GridSearchCV"]
    H --> K["Lasso + GridSearchCV"]
    I --> L["Test-set evaluation"]
    J --> L
    K --> L
    L --> M["Compare RMSE · MAE · R²"]
    M --> N["Lasso Tuned: best test result"]
```

## 🧹 What happens to the data?

<table>
<tr>
<th align="left">Stage</th>
<th align="left">What this project does</th>
</tr>
<tr>
<td>Missing values</td>
<td>Imputes missing numerical values using the median. The source data contains 207 missing values in <code>total_bedrooms</code>.</td>
</tr>
<tr>
<td>Feature engineering</td>
<td>Creates <code>rooms_per_household</code>, <code>bedrooms_per_room</code> and <code>population_per_household</code>.</td>
</tr>
<tr>
<td>Categorical encoding</td>
<td>One-hot encodes <code>ocean_proximity</code> using <code>drop_first=True</code>.</td>
</tr>
<tr>
<td>Multicollinearity check</td>
<td>Calculates Variance Inflation Factor (VIF) for the encoded input features.</td>
</tr>
<tr>
<td>Data split</td>
<td>80% training (16,512 rows) and 20% testing (4,128 rows), with <code>random_state=42</code>.</td>
</tr>
<tr>
<td>Scaling</td>
<td>Fits <code>StandardScaler</code> on training features and transforms the test features.</td>
</tr>
</table>

<details>
<summary><b>🧪 See the engineered features</b> — Expand</summary>

| New feature | Calculation |
|---|---|
| `rooms_per_household` | `total_rooms / households` |
| `bedrooms_per_room` | `total_bedrooms / total_rooms` |
| `population_per_household` | `population / households` |

</details>

## 🧠 Models & tuning

| Model | Regularization | Role in this project |
|---|---|---|
| OLS / Linear Regression | None | Baseline model |
| Ridge Regression | L2 | Penalizes squared coefficient size |
| Lasso Regression | L1 | Can shrink some coefficients to zero |

**GridSearchCV setup:** 5-fold cross-validation, scoring by negative root mean squared error, and the alpha grid:

`[0.001, 0.01, 0.1, 1, 10, 100]`

<div align="center">

| Tuned model | Selected alpha | Cross-validation RMSE |
|---|---:|---:|
| Ridge | **10** | 67,843.32 |
| Lasso | **100** | 67,835.99 |

</div>

## 📈 Visual results

The notebook creates the following plots. To show them here on GitHub, save each plot into the `outputs/` folder using the filenames below.

<table>
<tr>
<td width="50%" align="center">

**Actual vs. Predicted**

<br>

![Actual vs Predicted](outputs/actual_vs_predicted.png)

</td>
<td width="50%" align="center">

**Residual distribution**

<br>

![Residual distribution](outputs/residual_distribution.png)

</td>
</tr>
<tr>
<td width="50%" align="center">

**Model error comparison**

<br>

![Model comparison](outputs/model_comparison.png)

</td>
<td width="50%" align="center">

**Ridge coefficients**

<br>

![Ridge coefficients](outputs/ridge_coefficients.png)

</td>
</tr>
</table>

<details>
<summary><b>📉 What are residuals?</b> — Expand</summary>

A residual is the difference between an actual value and its predicted value:

`Residual = Actual value − Predicted value`

The notebook plots the residual distribution for Ridge and compares residual density curves for OLS, Ridge and Lasso.

</details>

## 🧰 Tools & libraries

<p>
<img alt="Python" src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white">
<img alt="Pandas" src="https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white">
<img alt="NumPy" src="https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white">
<img alt="Matplotlib" src="https://img.shields.io/badge/Matplotlib-11557C?style=flat-square">
<img alt="Seaborn" src="https://img.shields.io/badge/Seaborn-4C72B0?style=flat-square">
<img alt="Scikit--learn" src="https://img.shields.io/badge/Scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white">
<img alt="Statsmodels" src="https://img.shields.io/badge/Statsmodels-4051B5?style=flat-square">
<img alt="Jupyter" src="https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white">
</p>

## 🚀 Run the project

1. **Clone this repository**
   ```bash
   git clone YOUR_REPOSITORY_URL
   cd California_Housing_Price_Prediction
   ```

2. **Install the dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Keep the dataset in the project folder**

   Dataset: [housing.csv](https://raw.githubusercontent.com/ageron/handson-ml2/master/datasets/housing/housing.csv)

4. **Open the notebook**
   ```bash
   jupyter notebook
   ```

5. Open `California_Housing_Price_Prediction.ipynb` and run the cells.

## 📁 Repository contents

```text
California_Housing_Price_Prediction/
│
├── California_Housing_Price_Prediction.ipynb
├── housing.csv
├── README.md
├── requirements.txt
│
└── outputs/
    ├── actual_vs_predicted.png
    ├── residual_distribution.png
    ├── model_comparison.png
    └── ridge_coefficients.png
```

## 🎓 Key takeaways

- Practiced an end-to-end regression workflow.
- Applied median imputation and one-hot encoding.
- Engineered housing-related ratio features.
- Examined multicollinearity with VIF.
- Compared unregularized, L1 and L2 regression.
- Tuned Ridge and Lasso with cross-validation.
- Evaluated predictions with RMSE, MAE and R².

---

<div align="center">

### Built with Python & Machine Learning

**Project by Hiteshri Gondane**

⭐ If you find this project useful, consider starring the repository.

</div>
