# CNN Model Design Tradeoffs on MNIST

A PyTorch project exploring how different convolutional neural network architectures affect classification accuracy, parameter count, and model size on the MNIST handwritten digit dataset.

This repository compares multiple CNN designs ranging from a lightweight baseline model to deeper residual-style and VGG-inspired architectures.

---

## Overview

Instead of only training a standard CNN, this project investigates an important deep learning question:

> How does increasing model complexity improve performance, and what cost does it introduce?

Four different architectures were implemented and evaluated.

---

## Implemented Models

### Original Baseline

A compact CNN model with standard convolution layers.

- Fast training
- Small parameter size
- Strong baseline performance

### Method 1 – Deeper Residual Style Network

A deeper CNN with shortcut connections inspired by residual learning.

- Better feature extraction
- Improved optimization
- Higher accuracy

### Method 2 – Bottleneck Variant

Introduces `1×1` convolution layers before larger kernels to reduce parameters.

- Better efficiency
- Strong performance-to-size ratio

### Method 3 – VGG-Inspired Deep CNN

A deeper architecture using stacked convolution blocks.

- Highest capacity
- Best final accuracy
- Largest model size

---

## Results Summary

| Model | Test Accuracy | Parameters | Estimated Size |
|------|---------------|------------|----------------|
| Original | 98.89% | 149K | 0.70 MB |
| Method 1 | 99.39% | 46.8M | 183 MB |
| Method 2 | 99.40% | 23.5M | 94.9 MB |
| Method 3 | **99.54%** | 128.8M | 496 MB |

These experiments show the tradeoff between:

- Accuracy
- Parameter count
- Storage cost
- Architectural complexity

---

## Repository Structure

```
cnn-model-design-tradeoffs/
├── original.py        # Baseline CNN
├── Method 1.py        # Residual-style deeper CNN
├── Method 2.py        # Bottleneck CNN with 1x1 conv
├── Method 3.py        # VGG-inspired deep CNN
├── dist_train.sh      # Training script
└── README.md
```

---

## Tech Stack

- Python
- PyTorch
- NumPy
- Matplotlib
- Torchsummary

## Key Learning Outcomes

This project demonstrates understanding of:

- CNN architecture design
- Residual connections
- Bottleneck blocks
- VGG-style deep networks
- Accuracy vs model size tradeoffs
- Experimental benchmarking

---

## Why This Project Matters

Modern deep learning is not only about training models.

It is also about choosing the right architecture based on:

- Accuracy requirements
- Deployment constraints
- Memory limits
- Inference speed

This project explores those real-world considerations.

---

## Future Improvements

- CIFAR-10 experiments
- FLOPs comparison
- Inference latency benchmark
- Quantization tests
- Pruning integration

---