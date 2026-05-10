# Sparse Non-Orthogonal Weight Decomposition for MNIST Bilinear Models

This project investigates the interpretability of bilinear MNIST classifiers by employing a sparse, non-orthogonal factorization of class-specific interaction matrices.

## Overview

Unlike standard orthogonal eigendecomposition, which often merges distinct visual features into uninterpretable components, this approach uses a custom factorization method. By applying total variation (TV) penalties for smooth, stroke-like features and L1 penalties for sparsity, along with a weak duplicate penalty, the model learns human-interpretable digit concepts (such as strokes, loops, and curves) that naturally overlap across digit classes.

## Contents

- `sparse_nonorthogonal_mnist.ipynb`: The Jupyter notebook that trains a bilinear MNIST model, extracts the interaction matrices, and applies sparse non-orthogonal factorization.
- `requirements.txt`: Python dependencies required to run the notebook.

## Getting Started

1. Install the required dependencies:
   ```bash
   pip install -r requirements.txt
   ```
2. Open and run the `sparse_nonorthogonal_mnist.ipynb` notebook to see the comparison between eigendecomposition and sparse non-orthogonal factorization.