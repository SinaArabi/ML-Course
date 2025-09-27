# CNN Forward Pass with Residual Connections

This project is part of the **Machine Learning Course (Fall 2024)** practical assignments.  
The task focuses on implementing a **Convolutional Neural Network (CNN)** and performing a forward pass with **Residual Connections** using **PyTorch**.

## Problem Description
In this assignment, you are asked to:
1. Implement the forward pass of a **CNN** with:
   - A **5x5 convolution filter**.
   - **ReLU activation**.
   - **Skip (residual) connections**.
2. Apply **global average pooling** to the output of the network.
3. Visualize the intermediate matrices at each step.

The goal is to understand how **convolutional layers** work in practice and how **residual connections** can help with gradient flow during backpropagation.

## Methods
- **Convolution**: Apply a **5x5 filter** on the input image (matrix).
- **ReLU Activation**: After convolution, apply **ReLU** to introduce non-linearity.
- **Residual Connection**: Add the input matrix to the output matrix, preserving the original features.
- **Global Average Pooling**: Perform pooling to reduce the output to a single value per feature map.

The operations are implemented step by step, and intermediate results are visualized.

## Repository Structure
```
cnn_forward_pass_residual/
 ├── cnn_forward_pass_residual.ipynb
 └── README.md
```

## Dependencies
The following Python libraries are required:
- `numpy`
- `matplotlib`
- `torch`

Install them with:
```bash
pip install numpy matplotlib torch
```

## How to Run
1. Open the notebook `cnn_forward_pass_residual.ipynb`.
2. Run all cells to implement the forward pass and visualize the results.

## Notes
- This project helps in understanding the basic operations in a **CNN**, especially the importance of **residual connections** for better training in deep networks.
- The implementation also visualizes the intermediate steps, which is crucial for debugging and understanding the network's behavior.

---

**Course:** Machine Learning (Fall 2024)  
**Instructor:** Dr. Hamed Malek  
**Contributors:** Sina Arabi
