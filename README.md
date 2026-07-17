# Skin Cancer Malignant vs Benign Classification

## Description
This project focuses on classifying skin lesions into two categories:
- Benign (non-cancerous)
- Malignant (cancerous)

A Convolutional Neural Network (CNN) model is developed to analyze skin lesion images and classify them accurately.

## Dataset
Dataset Name: Skin Cancer Malignant vs Benign

The dataset contains images of skin lesions divided into two classes:
- Benign
- Malignant

The dataset was obtained from Kaggle.

## Methodology
The project workflow includes:

- Loading and preprocessing images
- Resizing images to 180x180 pixels
- Normalizing pixel values
- Data augmentation
- Building a CNN model
- Training and evaluating the model

## Model Architecture
The CNN model consists of:

- Convolutional layers
- Max Pooling layers
- Dense layers
- Dropout layer
- Softmax output layer

## Results
The model achieved approximately:

- Training Accuracy: 91%
- Validation Accuracy: 80%

## Technologies Used

- Python
- TensorFlow / Keras
- OpenCV
- NumPy
- Scikit-learn
- Matplotlib

## How to Run

1. Install the required libraries:
2. Open the notebook:
3. Run all cells to train the model.