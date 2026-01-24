# Image Classification using CNN 🧠📷

## 📌 Project Overview
This project implements an **Image Classification system using Convolutional Neural Networks (CNN)** 
built with **TensorFlow and Keras**. The model is trained on the **CIFAR-10 dataset** to classify images 
of objects and animals into 10 categories.

## 🚀 Technologies Used
- Python
- TensorFlow / Keras
- NumPy
- Matplotlib

## 🏗️ Project Architecture
1. Image Input (32x32 RGB)
2. Convolution + ReLU
3. Max Pooling
4. Fully Connected Layers
5. Softmax Output

## 📂 Project Structure
```
Image_Classification_CNN/
│── model.py
│── train.py
│── requirements.txt
│── screenshots/
│   ├── training_accuracy.png
│   ├── training_loss.png
```

## ⚙️ How to Run
```bash
pip install -r requirements.txt
python train.py
```

## 📊 Results
- Achieves good accuracy on CIFAR-10 dataset
- Model saved as `cnn_model.h5`
- Training accuracy and loss visualized

## 🔮 Future Enhancements
- Use custom datasets (medical images, animals, vehicles)
- Apply data augmentation
- Deploy using Flask or Streamlit

## 👩‍💻 Author
Komal Holkar