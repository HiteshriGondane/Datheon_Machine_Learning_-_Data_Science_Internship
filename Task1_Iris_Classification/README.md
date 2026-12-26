# 🌸 Iris Flower Classification

![Iris Botanical Banner](https://capsule-render.vercel.app/api?type=waving&color=0:EDF5E8,50:F8E8EF,100:E8DDF5&height=180&section=header&text=IRIS%20FLOWER%20CLASSIFICATION&fontSize=32&fontColor=405B49)

<p align="center">
  ![Datheon](https://img.shields.io/badge/Internship-Datheon-789B76?style=for-the-badge)
  ![Machine Learning](https://img.shields.io/badge/Domain-Machine_Learning-C58DAA?style=for-the-badge)
  ![Week 1](https://img.shields.io/badge/Task-Week_1-F0B9A8?style=for-the-badge)
  ![Completed](https://img.shields.io/badge/Status-Completed-719B82?style=for-the-badge)
</p>

<p align="center"><i>🌿 Turning flower measurements into intelligent predictions.</i></p>

---

## 🌷 Welcome to the Iris Garden

This project is part of **Week 1 – Task 1** of my 4-week Datheon Artificial Intelligence, Machine Learning & Data Science Internship.

The objective is to develop an end-to-end multi-class classification pipeline using the Iris Flower Dataset and compare two machine learning algorithms.

## 🌺 Meet the Three Iris Flowers

Explore the three beautiful species that our machine learning models learn to identify.

| 🌸 Iris Setosa | 🌷 Iris Versicolor | 🌺 Iris Virginica |
|:---:|:---:|:---:|
| ![Iris Setosa](https://upload.wikimedia.org/wikipedia/commons/a/a7/Irissetosa1.jpg) | ![Iris Versicolor](https://upload.wikimedia.org/wikipedia/commons/2/27/Blue_Flag%2C_Ottawa.jpg) | ![Iris Virginica](https://upload.wikimedia.org/wikipedia/commons/9/9f/Iris_virginica.jpg) |
| **Setosa** | **Versicolor** | **Virginica** |

## 🌼 Project at a Glance

| 🌸 150 Samples | 📏 4 Features | 🌺 3 Classes | 🤖 2 Models |
|:---:|:---:|:---:|:---:|

## 🌱 Explore the Dataset

The Iris dataset contains 150 flower samples, four numerical measurements and three target species.

| Feature | Description |
|---|---|
| Sepal Length | Length of the sepal |
| Sepal Width | Width of the sepal |
| Petal Length | Length of the petal |
| Petal Width | Width of the petal |
| Species | Target flower category |

## 🛠️ Technology Garden

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge)
![Seaborn](https://img.shields.io/badge/Seaborn-4C72B0?style=for-the-badge)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)

## 🦋 Machine Learning Workflow

```mermaid
flowchart TD
    A["🌸 Iris Dataset"] --> B["🔍 Data Exploration"]
    B --> C["🧹 Data Preparation"]
    C --> D["✂️ Train-Test Split 80:20"]
    D --> E["📏 StandardScaler"]
    E --> F["🤖 Model Training"]
    F --> G["Logistic Regression"]
    F --> H["Decision Tree"]
    G --> I["📊 Model Evaluation"]
    H --> I
    I --> J["🏆 Performance Comparison"]
    J --> K["🌼 Predictions & Visualization"]

    style A fill:#F8E8EF,stroke:#C58DAA,color:#405B49
    style B fill:#EDF5E8,stroke:#789B76,color:#405B49
    style C fill:#EDF5E8,stroke:#789B76,color:#405B49
    style D fill:#F8E8EF,stroke:#C58DAA,color:#405B49
    style E fill:#E8DDF5,stroke:#A58BBF,color:#405B49
    style F fill:#EDF5E8,stroke:#789B76,color:#405B49
    style G fill:#F8E8EF,stroke:#C58DAA,color:#405B49
    style H fill:#F8E8EF,stroke:#C58DAA,color:#405B49
    style I fill:#E8DDF5,stroke:#A58BBF,color:#405B49
    style J fill:#EDF5E8,stroke:#789B76,color:#405B76
    style K fill:#F8E8EF,stroke:#C58DAA,color:#405B49
```

<details>
<summary>🔎 Explore all 12 workflow steps</summary>

1. Import Python libraries.
2. Load the Iris dataset.
3. Perform Exploratory Data Analysis.
4. Separate features and target.
5. Split data into training and testing sets.
6. Apply StandardScaler.
7. Train Logistic Regression.
8. Train Decision Tree Classifier.
9. Evaluate both models.
10. Compare model performance.
11. Generate classification reports and confusion matrices.
12. Visualize PCA-based decision boundaries.

</details>

## 🤖 Meet the Two Models

| 🌿 Logistic Regression | 🌸 Decision Tree |
|---|---|
| Predicts class probabilities. | Uses tree-like decision rules. |
| Learns relationships between features. | Splits data based on feature values. |
| Provides a classification baseline. | Learns rules to classify flower species. |

## 📊 Model Evaluation Garden

| Metric | What it measures |
|---|---|
| 🎯 Accuracy | Overall correct predictions |
| Precision | Correctness of positive predictions |
| Recall | Ability to identify actual classes |
| F1-Score | Balance between precision and recall |

**Visualizations included in the notebook:**

- 🌼 Pair Plot
- 📊 Model Performance Comparison
- 🔥 Confusion Matrix Heatmaps
- 📈 Classification Reports
- 🦋 PCA-based Decision Boundary Plots

<details>
<summary>📈 Explore the visualizations</summary>

| Visualization | Purpose |
|---|---|
| Pair Plot | Understand feature relationships |
| Bar Chart | Compare model performance |
| Confusion Matrix | Inspect correct and incorrect predictions |
| Decision Boundary | Visualize class separation |

</details>

## 📂 Project Files

```text
Week1_Task1_Iris_Classification/
│
├── 📓 Iris_Classification.ipynb
├── 📄 iris.csv
└── 📘 README.md
```

[![Open Notebook](https://img.shields.io/badge/OPEN-Jupyter_Notebook-EA8C55?style=for-the-badge&logo=jupyter&logoColor=white)](./Iris_Classification.ipynb)

## ▶️ Run the Project

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

1. Open Jupyter Notebook.
2. Keep the CSV and notebook in the same folder.
3. Open `Iris_Classification.ipynb`.
4. Run all cells sequentially.

## 🎓 What I Learned

![EDA](https://img.shields.io/badge/EDA-Exploratory_Analysis-789B76?style=flat-square)
![Preprocessing](https://img.shields.io/badge/Preprocessing-Feature_Scaling-C58DAA?style=flat-square)
![Machine Learning](https://img.shields.io/badge/ML-Supervised_Learning-F0B9A8?style=flat-square)
![Evaluation](https://img.shields.io/badge/Evaluation-Model_Metrics-719B82?style=flat-square)

- Built an end-to-end classification pipeline.
- Understood supervised learning algorithms.
- Practiced data preprocessing and feature scaling.
- Evaluated multi-class classification models.
- Visualized model predictions and decision boundaries.



---


<img width="1672" height="941" alt="image" src="https://github.com/user-attachments/assets/de31e168-2363-41c4-a91a-4db6e6013475" />
