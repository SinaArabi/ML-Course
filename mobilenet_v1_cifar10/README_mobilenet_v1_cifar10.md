# MobileNet V1 Implementation on CIFAR-10 using PyTorch

This project is part of the **Machine Learning Course (Fall 2024)** practical assignments.  
The task focuses on implementing the **MobileNet V1** architecture for image classification on the **CIFAR-10 dataset**.

## Problem Description
In this assignment, you are tasked with:
1. Implementing **MobileNet V1** using **depth-wise separable convolutions** and **inverted residual connections**.
2. Training and evaluating **MobileNet V1** on the **CIFAR-10 dataset**.
3. Comparing the performance of **MobileNet V1** with a traditional **CNN** on CIFAR-10.
4. Experimenting with **width multiplier** and **resolution multiplier** to optimize the model's performance.

## Methods
- **MobileNet V1 Architecture**
  - Implementation using **depth-wise separable convolutions** and **inverted residual connections** for efficient processing.
  
- **Dataset**
  - The model is trained and evaluated on the **CIFAR-10 dataset**.

- **Training & Evaluation**
  - **Adam optimizer** and **cross-entropy loss** for training.
  - Evaluation on accuracy, and performance comparison with a traditional CNN model.

- **Hyperparameters**
  - Experimenting with different values for the **width multiplier** and **resolution multiplier**.

## Repository Structure
```
mobilenet_v1_cifar10/
 ├── mobilenet_v1_cifar10.ipynb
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
1. Open the notebook `mobilenet_v1_cifar10.ipynb`.
2. Run all cells to implement the MobileNet V1 model and train it on CIFAR-10.
3. Explore the performance and experiment with hyperparameters like **width multiplier** and **resolution multiplier**.

---

**Course:** Machine Learning (Fall 2024)  
**Instructor:** Dr. Hamed Malek  
**Contributors:** Sina Arabi
