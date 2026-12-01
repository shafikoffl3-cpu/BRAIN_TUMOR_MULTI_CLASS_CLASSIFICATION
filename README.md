# 🧠 Brain Tumor Classification Using Deep Learning

## 📌 Project Overview
This project uses Deep Learning and Convolutional Neural Networks (CNN) to classify brain tumors from MRI (Magnetic Resonance Imaging) images into four different categories.

## 🎯 Project Objective
To develop a CNN-based model that can automatically classify brain MRI images into different tumor categories using image processing and deep learning techniques.

## 🛠️ Technologies Used
- Python
- Google Colab
- TensorFlow
- Keras
- CNN (Convolutional Neural Network)
- NumPy
- Matplotlib

## 📂 Dataset Details
- Training Images: 2,297
- Validation Images: 573
- Image Size: 224 × 224 × 3
- Batch Size: 32
- Classification: Multi-Class Classification

## 🔍 Classification Categories
1. Glioma Tumor
2. Meningioma Tumor
3. No Tumor
4. Pituitary Tumor

## ⚙️ Model Architecture
- Convolutional Layer (32 Filters)
- Max Pooling Layer
- Convolutional Layer (64 Filters)
- Max Pooling Layer
- Convolutional Layer (128 Filters)
- Max Pooling Layer
- Flatten Layer
- Dense Layer (128 Neurons)
- Output Layer (4 Neurons with Softmax Activation)

## 📊 Model Configuration
- Optimizer: Adam
- Loss Function: Categorical Crossentropy
- Evaluation Metric: Accuracy
- Training Epochs: 5

## 📈 Training Results
- Final Training Accuracy: 98.61%
- Final Validation Accuracy: 71.90%

## 🚀 Project Workflow
1. Import required libraries.
2. Load the brain MRI dataset.
3. Resize and normalize MRI images.
4. Divide data into training and validation sets.
5. Build the CNN model.
6. Train and validate the model.
7. Save the trained model.
8. Load the saved model.
9. Predict the tumor category from MRI images.

## 🔮 Future Improvements
- Improve validation performance.
- Reduce overfitting.
- Explore advanced CNN architectures.
- Develop a web-based prediction application.
- Implement Explainable AI techniques.

## ⚠️ Disclaimer
This project is developed for educational and research purposes only. It is not intended to replace professional medical diagnosis.

## 👨‍💻 Author
**MOHAMMED SHAFIK A**

B.Tech – Artificial Intelligence and Data Science

Sethu Institute of Technology
