# Deep Learning Models with PyTorch

A comprehensive exploration of deep learning architectures for different problems using PyTorch. This project implements and compares Artificial Neural Networks (ANN), Convolutional Neural Networks (CNN), and Recurrent Neural Networks (RNN) using PyTorch.

## Overview

This repository demonstrates the implementation of multiple neural network architectures for clothing image classification. The Fashion MNIST dataset contains 70,000 grayscale images (28×28 pixels) of 10 clothing categories.

## Dataset

- **Name**: Fashion MNIST
- **Samples**: 70,000 images (60,000 training, 10,000 testing)
- **Classes**: 10 clothing categories (T-shirt, Trouser, Pullover, Dress, Coat, Sandal, Shirt, Sneaker, Bag, Ankle boot)
- **Image Size**: 28×28 pixels (grayscale)
- **Format**: CSV and binary (.idx files)

## Models Implemented

### 1. Artificial Neural Network (ANN)
- Sequential fully connected layers
- Batch normalization and dropout for regularization
- Hyperparameter optimization using Optuna (Bayesian optimization)
- File: `ANN.ipynb`

### 2. Convolutional Neural Network (CNN)
- Convolutional layers for feature extraction
- Max pooling for dimensionality reduction
- Fully connected layers for classification
- File: `CNN.ipynb` (upcoming)

### 3. Recurrent Neural Network (RNN)
- LSTM/GRU-based sequential processing
- Designed for temporal pattern recognition
- File: `RNN.ipynb` (upcoming)

## Installation

### Requirements
- Python 3.8+
- PyTorch
- pandas
- scikit-learn
- optuna
- matplotlib
- jupyter

### Setup

```bash
# Clone or navigate to the project directory
cd "Fashion MNIST"

# Install required packages
pip install torch pandas scikit-learn optuna matplotlib jupyter ipywidgets nbformat

# Upgrade optional packages for Jupyter support
pip install --upgrade jupyter ipywidgets tqdm
