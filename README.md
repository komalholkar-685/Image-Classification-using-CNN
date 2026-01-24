# Image Classification using CNN (TensorFlow/Keras)

## Overview
This project implements a Convolutional Neural Network (CNN) for image classification
using TensorFlow and Keras. The model is trained on the CIFAR-10 dataset and can classify
images into 10 categories (animals and objects).

## Features
- CNN model built with Keras
- Uses CIFAR-10 dataset
- Training and evaluation script
- Easy to extend to custom datasets

## Requirements
- Python 3.8+
- TensorFlow
- NumPy
- Matplotlib

## How to Run
```bash
pip install -r requirements.txt
python train.py
```

## Dataset
CIFAR-10 (automatically downloaded by Keras)

## Output
- Trained model saved as `cnn_model.h5`
- Training accuracy and loss plots