🔹 Project Overview

This project implements a CNN-based image classification system to simulate an automated CCTV recording system. The goal is to reduce storage usage by recording only when specific objects are detected.

🔹 Dataset
Fashion-MNIST dataset (60,000 training, 10,000 testing)
28x28 grayscale images
10 classes
🔹 Model Architecture
2 Convolutional Layers
MaxPooling Layers
Dense Layers
Softmax Output
🔹 Results
Training Accuracy: ~95%
Validation Accuracy: ~90%
Test Accuracy: ~89.6%
🔹 Key Insights
Model shows mild overfitting after epoch 6
High confusion among similar classes (Shirt, T-shirt, Pullover)
Better performance on distinct classes (Trouser, Sneaker)
