# MLP (Multi-Layer Perceptron) for Binary Classification on Iris Dataset

This project is part of the **Machine Learning Course (Fall 2024)** practical assignments.  
The task is to implement a **Multi-Layer Perceptron (MLP)** for binary classification using the **Iris dataset**.

## Problem Description
In this assignment, we are required to:
1. Implement a **fully functional MLP** from scratch without using any external libraries (such as NumPy).
2. Use the **Iris dataset** and transform it into a **binary classification** problem:
   - Classify if a flower is **Setosa** (label: 1) or **Not Setosa** (label: -1).
   
We will build the network, implement **forward propagation**, and apply **backpropagation** using **automatic differentiation** to update the model's weights.

## Methods
- **Neural Network Architecture**
  - A basic MLP with **fully connected layers**.
  - **Sigmoid activation** function for binary classification.
  - **Backpropagation** algorithm for weight updates.
  - **Automatic differentiation** (reverse mode) to compute gradients during backpropagation.
  
- **Dataset**
  - **Iris dataset** is transformed into a binary classification dataset, with the task being to predict whether the flower is **Setosa** or **Not Setosa**.
  
- **Optimization**
  - **Stochastic Gradient Descent (SGD)** to minimize the loss function.
  - **Cross-Entropy loss** for binary classification.

## Repository Structure
```
mlp_binary_classification_iris/
 ├── mlp_binary_classification_iris.ipynb
 └── README.md
```

## Dependencies
Since we are not allowed to use external libraries like **NumPy**, the implementation will rely purely on **PyTorch** for tensor operations and optimization.

## How to Run
1. Open the notebook `mlp_binary_classification_iris.ipynb`.
2. Run all cells sequentially to implement and train the MLP.
3. Test the model's performance using the Iris dataset (Setosa vs. Non-Setosa).

## Notes
- The implementation avoids using high-level functions, and you will manually implement key parts of the neural network, such as forward propagation, backpropagation, and gradient updates.
- This project introduces basic concepts of **automatic differentiation** and **neural network training**.

---

**Course:** Machine Learning (Fall 2024)  
**Instructor:** Dr. Hamed Malek  
**Contributors:** Sina Arabi
