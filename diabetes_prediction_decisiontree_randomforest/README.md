# Diabetes Prediction using Decision Trees and Random Forests

This project is part of the **Machine Learning Course (Fall 1403)** practical assignments.  
The task focuses on building classification models to predict whether a patient has diabetes based on clinical features.

## Problem Description

We are provided with a dataset (`data1.csv`) containing several medical predictor variables such as:

- Number of pregnancies
- Body Mass Index (BMI)
- Insulin level
- Age
- Other health indicators

The target variable is a binary outcome indicating whether the patient is **diabetic (1)** or **not diabetic (0)**.  
The goal is to:

1. Train a **Decision Tree** classifier on the dataset.
2. Tune hyperparameters and report improvements.
3. Train a **Random Forest** classifier and compare results with the Decision Tree.
4. Evaluate both models using **Accuracy, Precision, and Recall**.

## Methods

- **Data Preprocessing**

  - Train-test split (80–20)
  - Standardization of features to avoid scale imbalances

- **Decision Tree Classifier** (`sklearn.tree.DecisionTreeClassifier`)

  - Initial parameters:
    - `max_depth=5`
    - `min_samples_split=10`
    - `min_samples_leaf=5`
    - `criterion="gini"`
    - `max_features="sqrt"`
  - Hyperparameter tuning performed for:
    - `max_depth` (best at **6**)
    - `min_samples_leaf` (best at **15**)

- **Random Forest Classifier** (`sklearn.ensemble.RandomForestClassifier`)
  - Tested with varying `n_estimators` and tree depths
  - Best results achieved with **150 trees** and **max_depth=2**

## Results

- **Decision Tree**

  - Accuracy: ~0.76
  - Precision: ~0.66
  - Recall: ~0.67
  - Best tuned accuracy: **0.779**

- **Random Forest**
  - Accuracy: ~0.73 (default)
  - Precision: ~0.60
  - Recall: ~0.78
  - Best tuned accuracy: **0.792**

👉 The Random Forest outperformed the single Decision Tree after hyperparameter tuning, showing more robustness and better generalization.

## Repository Structure

```
diabetes_prediction_decisiontree_randomforest/
 ├── diabetes_prediction_decisiontree_randomforest.ipynb
 └── README.md
```

## Dependencies

The following Python libraries are required:

- `numpy`
- `pandas`
- `matplotlib`
- `scikit-learn`

Install them with:

```bash
pip install numpy pandas matplotlib scikit-learn
```

## How to Run

1. Open the notebook `diabetes_prediction_decisiontree_randomforest.ipynb`.
2. Make sure the dataset `data1.csv` is placed in the same directory.
3. Run the cells sequentially to preprocess data, train models, and view evaluation metrics.

---

**Course:** Machine Learning (Fall 2024)  
**Instructor:** Dr. Hamed Malek  
**Contributors:** Sina Arabi
