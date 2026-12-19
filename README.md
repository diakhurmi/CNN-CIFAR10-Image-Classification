
# CNN-Based Image Classification using CIFAR-10

## Overview
This project implements a Convolutional Neural Network (CNN) using PyTorch to classify images from the CIFAR-10 dataset into 10 different categories.

It demonstrates the fundamentals of deep learning, image classification, CNN architecture, model training, and evaluation.

## Dataset
The CIFAR-10 dataset consists of 60,000 color images of size 32x32 pixels, divided into 10 classes.

**Classes:**
- Airplane
- Automobile
- Bird
- Cat
- Deer
- Dog
- Frog
- Horse
- Ship
- Truck

The dataset contains:
- 50,000 training images
- 10,000 testing images

The dataset is loaded using PyTorch's torchvision library.

## Technologies Used
- Python
- PyTorch
- Torchvision
- NumPy
- Matplotlib
- Jupyter Notebook

## CNN Architecture
The project uses a Convolutional Neural Network consisting of:
- Convolutional layers for feature extraction
- Activation functions for introducing non-linearity
- Pooling layers for dimensionality reduction
- Fully connected layers for classification
- Softmax-based class prediction (where applicable)

## Implementation
The notebook covers:
1. Importing required libraries
2. Loading and preprocessing the CIFAR-10 dataset
3. Creating DataLoaders for training and testing
4. Building the CNN model
5. Defining the loss function and optimizer
6. Training the model using backpropagation
7. Evaluating model performance on test data

## Project Structure

```text
dl-4/
│
├── CNN_for_CIFAR10.ipynb
├── README.md
└── .gitignore
```

## How to Run

1. Clone this repository:

   ```bash
   git clone YOUR_REPOSITORY_URL
   ```

2. Install the required libraries:

   ```bash
   pip install torch torchvision numpy matplotlib jupyter
   ```

3. Open the notebook:

   ```bash
   jupyter notebook CNN_for_CIFAR10.ipynb
   ```

4. Run the notebook cells sequentially.

The CIFAR-10 dataset can be downloaded automatically through torchvision when loading it with `download=True`.

## Learning Outcomes
- Understanding CNN architecture and its components.
- Working with image datasets using PyTorch.
- Understanding forward propagation and backpropagation.
- Training and evaluating deep learning models.
- Understanding image classification using neural networks.

---

**Author:** Dia Khurmi

**Domain:** Deep Learning | Computer Vision

**Framework:** PyTorch
