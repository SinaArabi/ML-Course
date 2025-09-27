# Stroke Prediction using K-Nearest Neighbors (KNN)

This project is part of the **Machine Learning Course (Fall 2024)** practical assignments.  
The task focuses on predicting whether a patient has experienced a stroke, based on clinical and demographic features.

## Problem Description
We are provided with a dataset (`data2.csv`) containing patient information such as:
- Age  
- BMI  
- Smoking status  
- Marital status  
- Residence type  
- Other health indicators  

The target variable indicates whether the patient has had a **stroke (1)** or not **(0)**.  
The dataset is imbalanced, so special care is required for preprocessing and modeling.

The goals are:
1. Handle missing values and categorical features appropriately.  
2. Apply techniques for dealing with **imbalanced data**: oversampling, undersampling, and weighted learners.  
3. Implement a **K-Nearest Neighbors (KNN)** algorithm **from scratch**.  
4. Compare results with scikit-learn’s `KNeighborsClassifier`.  
5. Tune hyperparameters (`k`, distance metric, etc.) to maximize performance.  
6. Evaluate models with **Accuracy, Precision, Recall, and F1-score**.

## Methods
- **Data Preprocessing**
  - Removal of irrelevant features (e.g., ID column).  
  - Handling missing values using strategies like mean/median for numeric features and most-frequent for categorical features.  
  - One-hot encoding of categorical variables.  
  - Standardization/normalization of numerical features.  

- **Imbalance Handling**
  - Oversampling (e.g., SMOTE).  
  - Undersampling (e.g., NearMiss, random sampling).  
  - Weighted learners (assigning higher cost to minority class errors).  

- **KNN Implementation**
  - Custom implementation using Euclidean distance.  
  - Prediction based on majority voting among nearest neighbors.  
  - Evaluation with `classification_report`.  

- **Hyperparameter Tuning**
  - GridSearchCV on `k` (1–20) and distance metrics (`euclidean`, `manhattan`, `minkowski`, `cosine`).  
  - 5-fold cross validation.  

## Results
- **Manual KNN (initial):** F1-score ~0.60  
- **After preprocessing improvements:** F1-score ~0.73  
- **After hyperparameter tuning:** Best F1-score ~0.76 (k=15, Euclidean/Minkowski)  

👉 Careful preprocessing and parameter tuning significantly improved performance on this imbalanced dataset.

## Repository Structure
```
stroke_prediction_knn/
 ├── stroke_prediction_knn.ipynb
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
2. Open the notebook `stroke_prediction_knn.ipynb`.  
3. Run all cells sequentially to preprocess data, train KNN models, and evaluate performance.  

---

**Course:** Machine Learning (Fall 2024)  
**Instructor:** Dr. Hamed Malek  
**Contributors:** Sina Arabi
