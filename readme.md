# MNIST Handwritten Digit Classification using ANN
## Project Overview

This project implements an Artificial Neural Network (ANN) to classify handwritten digits from the MNIST dataset. The model is built using TensorFlow and Keras, and it is trained to recognize digits (0–9) from grayscale images.

The goal of this project is to understand the full deep learning workflow — from data preprocessing and model building to evaluation and deployment.

## Dataset

The dataset used is the MNIST dataset, which contains:

60,000 training images
10,000 testing images
Each image is 28 × 28 pixels (grayscale)
Labels range from 0 to 9
### Project Workflow
1. Data Loading
Loaded dataset using Keras built-in datasets
2. Data Preprocessing
Normalized pixel values to range [0, 1]
Applied one-hot encoding to labels
3. Data Visualization
Displayed sample handwritten digits using Matplotlib
4. Model Architecture

The ANN model consists of:

- Flatten layer (input layer)
- Dense layer (128 neurons, ReLU)
- Dropout layer (0.3) to prevent overfitting
- Dense layer (64 neurons, ReLU)
- Dropout layer (0.3)
- Output layer (10 neurons, Softmax)
### Model Training
- Optimizer: Adam
- Loss Function: Categorical Crossentropy
- Metrics: Accuracy
- Epochs: 10
- Batch Size: 128
- Validation Split: 10%



## Model Evaluation

- Plotted training vs validation accuracy across epochs
- Confusion Matrix: Generated confusion matrix to evaluate prediction performance across all classes as can be seen in the python file.
- The model achieved ~98% accuracy on the test data

## Model Saving & Reloading


### Saved trained model using:

model.save("mnist_ann_model.h5")

### Reloaded model for evaluation:

load_model("mnist_ann_model.h5")
## Technologies Used
Python
TensorFlow / Keras
NumPy
Matplotlib
Seaborn
Scikit-learn