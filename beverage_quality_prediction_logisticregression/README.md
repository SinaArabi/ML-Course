# Beverage Quality Prediction using Logistic Regression

This project is part of the **Machine Learning Course (Fall 2024)** practical assignments.  
The task focuses on predicting the quality of beverages based on their chemical properties.

## Problem Description
We are provided with a dataset (`data2.csv`) containing beverage samples with features such as:
- Fixed acidity  
- Volatile acidity  
- Citric acid  
- Other chemical attributes  

The target variable is the **quality score (0–10)**.  
The goal is to build a **multiclass classification model** that can predict beverage quality accurately.

## Methods
- **Data Preprocessing**
  - Handling missing values with strategies like mean/median imputation.  
  - Removal of extreme outliers.  
  - Train-test split for evaluation.  

- **Logistic Regression Implementation**
  - Implemented with **Softmax activation** for multiclass prediction.  
  - Loss function: **Cross-Entropy Loss**.  
  - Optimization performed via gradient descent.  

- **Evaluation Metrics**
  - **Accuracy**  
  - **F1-score**  
  - **Confusion Matrix**  

- **Softmax Analysis**
  - Discussed how probabilities are distributed across classes.  
  - Suggestions provided for improving calibration and performance (e.g., adjusting temperature scaling or regularization).  

## Results
- Logistic Regression achieved reasonable performance on beverage quality prediction.  
- Accuracy and F1-score metrics were reported.  
- Softmax outputs provided interpretable probability distributions, though further improvements could be made with advanced techniques.  

## Repository Structure
```
beverage_quality_prediction_logisticregression/
 ├── beverage_quality_prediction_logisticregression.ipynb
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
1. Place the dataset `data2.csv` in the same directory.  
2. Open the notebook `beverage_quality_prediction_logisticregression.ipynb`.  
3. Run all cells sequentially to preprocess data, train the model, and evaluate performance.  

---

**Course:** Machine Learning (Fall 2024)  
**Instructor:** Dr. Hamed Malek  
**Contributors:** Sina Arabi
