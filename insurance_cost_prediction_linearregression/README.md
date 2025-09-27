# Insurance Cost Prediction using Linear Regression

This project is part of the **Machine Learning Course (Fall 2024)** practical assignments.  
The task focuses on predicting medical insurance charges based on demographic and health-related factors.

## Problem Description
We are provided with a dataset (`data1.csv`) containing information such as:
- Age  
- Gender  
- Body Mass Index (BMI)  
- Smoking status  
- Number of children  
- Region  
- Medical charges (target variable)  

The goal is to design a **Linear Regression model** that can accurately predict medical charges.

## Methods
- **Data Preprocessing**
  - Train-test split for proper evaluation.  
  - Normalization/standardization where needed.  

- **Linear Regression Implementation**
  - Implemented using gradient descent.  
  - Loss functions considered: **MAE**, **MSE**, and **RMSE**.  
  - Visualization of error reduction across iterations.  
  - Analysis of weight updates and convergence.  

## Results
- The model was able to predict insurance costs with reasonable accuracy.  
- Error metrics (MAE, MSE, RMSE) were reported.  
- Training analysis showed weights converging to stable values, indicating model learning.  

👉 Linear Regression provides an interpretable model for insurance cost prediction, though performance can be further improved with feature engineering or regularization.

## Repository Structure
```
insurance_cost_prediction_linearregression/
 ├── insurance_cost_prediction_linearregression.ipynb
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
1. Place the dataset `data1.csv` in the same directory.  
2. Open the notebook `insurance_cost_prediction_linearregression.ipynb`.  
3. Run all cells sequentially to preprocess data, train the model, and evaluate performance.  

---

**Course:** Machine Learning (Fall 2024)  
**Instructor:** Dr. Hamed Malek  
**Contributors:** Sina Arabi
