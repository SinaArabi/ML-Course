# PyTorch Tensor Operations and Deep Learning Basics

This project is part of the **Machine Learning Course (Fall 2024)** practical assignments.  
The task focuses on fundamental tensor operations in **PyTorch** and introduces basic **deep learning components**, such as forward propagation, matrix multiplication, and normalization techniques.

## Problem Description
The exercises in this project help practice:
- Tensor creation, mutation, and slicing.
- Matrix multiplication on both **CPU** and **GPU**.
- One-hot encoding.
- Tensor reshaping, normalization, and element counting.
- Implementing basic tensor functions without relying on PyTorch's high-level APIs.

Functions like **`create_sample_tensor`**, **`mutate_tensor`**, **`normalize_columns`**, and others have been implemented in **`pytorch_basic.py`**.

The notebook (`pytorch_tensor_operations_deep_learning.ipynb`) contains tests, validations, and visualizations for these operations.

## Methods
- **Tensor Creation**: Using `torch.zeros`, `torch.full`, etc., to initialize tensors.  
- **Tensor Mutation**: Manipulating tensor values using specific indices.  
- **Matrix Multiplication**: Both batched and single matrix multiplication with `mm` for CPU, and `cuda` operations for GPU.  
- **Normalization**: Normalizing tensor columns manually without high-level methods like `torch.mean`.  
- **Deep Learning Tasks**: Including forward/backward propagation and basic deep learning components (like `dropout`, `batch normalization`).

## Repository Structure
```
pytorch_tensor_operations_deep_learning/
 ├── pytorch_tensor_operations_deep_learning.ipynb
 ├── pytorch_basic.py
 └── README.md
```

## Dependencies
The following Python libraries are required:
- `torch`
- `numpy`

Install with:
```bash
pip install torch numpy
```

## How to Run
1. Open the notebook `pytorch_tensor_operations_deep_learning.ipynb`.  
2. Ensure the script `pytorch_basic.py` is in the same directory.  
3. Run all cells to implement and validate tensor operations.

## Notes
- This project exercises basic tensor manipulation and PyTorch fundamentals, which are crucial for building and optimizing neural networks.
- GPU-enabled operations (like matrix multiplication on GPU) can be tested in a **Google Colab** environment by enabling GPU (`Runtime > Change runtime type > GPU`).

---

**Course:** Machine Learning (Fall 2024)  
**Instructor:** Dr. Hamed Malek  
**Contributors:** Sina Arabi
