# MNIST Classification using PyTorch

This project is part of the **Machine Learning Course (Fall 2024)** practical assignments.  
The task focuses on building and training a neural network to classify **MNIST** handwritten digits using **PyTorch**.

## Problem Description
In this assignment, we use the **MNIST dataset** to:
1. Build a neural network using **PyTorch**.
2. Train the model to classify handwritten digits (0-9).
3. Evaluate the model using **confusion matrix** for performance analysis.

## Methods
- **Neural Network Architecture**
  - Fully connected layers (MLP) or convolutional layers (CNN).
  - **ReLU** activation for hidden layers.
  - **Softmax** for the output layer to get class probabilities.
  
- **Optimization**
  - **Adam** or **SGD** optimizers for training.
  
- **Evaluation**
  - Performance evaluated using the **confusion matrix** to identify misclassified digits.

## Repository Structure
```
mnist_classification_pytorch/
 ├── mnist_classification_pytorch.ipynb
 └── README.md
```

## Dependencies
The following Python libraries are required:
- `torch`
- `torchvision`
- `matplotlib`
- `seaborn`
- `numpy`
- `scikit-learn`

Install them with:
```bash
pip install torch torchvision matplotlib seaborn numpy scikit-learn
```

## How to Run
1. Open the notebook `mnist_classification_pytorch.ipynb`.
2. Run all cells sequentially to train and test the MNIST classification model.
3. Visualize the results using the **confusion matrix** and other metrics.

---

**Course:** Machine Learning (Fall 2024)  
**Instructor:** Dr. Hamed Malek  
**Contributors:** Sina Arabi
