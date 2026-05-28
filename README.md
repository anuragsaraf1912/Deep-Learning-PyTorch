# Deep Learning Models with PyTorch

A comprehensive collection of deep learning projects implementing and comparing different neural network architectures using PyTorch. This repository includes image classification models for Fashion MNIST and a Question-Answer system using RNNs.

## 📁 Project Structure

```
ML DataSets/
├── Fashion MNIST/          # Image classification with ANNs, CNNs, and Transfer Learning
│   ├── ANN.ipynb           # Artificial Neural Network implementation
│   ├── CNN.ipynb           # Convolutional Neural Network implementation
│   ├── TransferLearning_CNN.ipynb  # Transfer Learning with pretrained models
│   ├── best_model_ANN.pth  # Pre-trained ANN model weights
│   ├── fashion-mnist_train.csv
│   ├── fashion-mnist_test.csv
│   └── [Binary data files]
└── Question-Answer/        # RNN-based Question-Answer system
    ├── RNN_Based_QnA.ipynb
    └── 100_Unique_QA_Dataset.csv
```

## 🎯 Overview

This repository demonstrates the implementation of multiple neural network architectures for different machine learning tasks:

### Fashion MNIST - Image Classification
Implements and compares different architectures for classifying clothing images from the Fashion MNIST dataset.

### Question-Answer - Sequence-to-Sequence Learning
Builds an RNN-based system for natural language question-answering tasks.

## 📊 Datasets

### Fashion MNIST Dataset
- **Samples**: 70,000 images (60,000 training, 10,000 testing)
- **Classes**: 10 clothing categories (T-shirt, Trouser, Pullover, Dress, Coat, Sandal, Shirt, Sneaker, Bag, Ankle boot)
- **Image Size**: 28×28 pixels (grayscale)
- **Format**: CSV and binary (.idx files)

### Question-Answer Dataset
- **Name**: 100 Unique QA Dataset
- **File**: `100_Unique_QA_Dataset.csv`
- **Purpose**: Training RNN models for sequence-to-sequence learning

## 🧠 Models Implemented

### Fashion MNIST - Image Classification

#### 1. Artificial Neural Network (ANN)
- Sequential fully connected layers with batch normalization
- Dropout regularization for preventing overfitting
- Hyperparameter optimization using Optuna (Bayesian optimization)
- **File**: `Fashion MNIST/ANN.ipynb`
- **Pre-trained Model**: `best_model_ANN.pth`

#### 2. Convolutional Neural Network (CNN)
- Convolutional layers for automatic feature extraction
- Max pooling for dimensionality reduction
- Fully connected layers for final classification
- **File**: `Fashion MNIST/CNN.ipynb`

#### 3. Transfer Learning with CNN
- Leverages pre-trained models for improved performance
- Fine-tuning approach on Fashion MNIST dataset
- **File**: `Fashion MNIST/TransferLearning_CNN.ipynb`

### Question-Answer - Sequence Learning

#### RNN-Based Question-Answer System
- Recurrent Neural Network architecture for sequence-to-sequence tasks
- Encoder-decoder pattern for QA tasks
- **File**: `Question-Answer/RNN_Based_QnA.ipynb`

## 💻 Installation

### Requirements
- Python 3.8+
- PyTorch
- pandas
- NumPy
- scikit-learn
- optuna
- matplotlib
- Jupyter Notebook

### Setup

```bash
# Install required packages
pip install torch pandas numpy scikit-learn optuna matplotlib jupyter ipywidgets

# Optional: For GPU support (CUDA)
pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu118
```

## 🚀 Usage

### Fashion MNIST Image Classification

1. **Navigate to the Fashion MNIST directory**:
   ```bash
   cd "Fashion MNIST"
   ```

2. **Open and run notebooks in Jupyter**:
   ```bash
   jupyter notebook ANN.ipynb
   jupyter notebook CNN.ipynb
   jupyter notebook TransferLearning_CNN.ipynb
   ```

### Question-Answer System

1. **Navigate to the Question-Answer directory**:
   ```bash
   cd "Question-Answer"
   ```

2. **Run the RNN-based QA notebook**:
   ```bash
   jupyter notebook RNN_Based_QnA.ipynb
   ```

## 📈 Key Features

- **Multiple Architecture Comparison**: Compare ANN, CNN, and Transfer Learning approaches
- **Hyperparameter Optimization**: Automated hyperparameter tuning with Optuna
- **Pre-trained Models**: Includes saved model weights for ANN
- **Real-world Datasets**: Uses Fashion MNIST and custom QA dataset
- **Well-documented Code**: Jupyter notebooks with detailed explanations
- **Data Handling**: Supports both CSV and binary data formats

## 🎓 Learning Outcomes

This project covers:
- Building neural networks from scratch with PyTorch
- Understanding CNN architecture and feature extraction
- Implementing transfer learning techniques
- Sequence-to-sequence modeling with RNNs
- Hyperparameter optimization and model tuning
- Model evaluation and performance metrics
- Saving and loading trained models

## 📝 Requirements Summary

All dependencies can be installed via pip:
```bash
pip install torch pandas numpy scikit-learn optuna matplotlib jupyter ipywidgets nbformat tqdm
```
