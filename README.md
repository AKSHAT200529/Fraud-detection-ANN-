📌 Project Overview

Credit card fraud is a significant challenge in digital payments. This project aims to build a deep learning model that can classify transactions as fraudulent or legitimate.

Key aspects include:

Handling imbalanced data

Training a neural network using Keras

Trying different activation functions such as tanh and LeakyReLU

Using class_weight to improve fraud detection


📂 Dataset

Source: Kaggle – Credit Card Fraud Detection Dataset

Transactions: 284,807

Fraud cases: 492 (0.17%)

All features except Time and Amount are PCA-transformed.

🧠 Model Details

Framework: TensorFlow / Keras

Model Type: Fully Connected Neural Network

Activations Tested:

relu

tanh

LeakyReLU

Loss Function: Binary Crossentropy

Optimizer: Adam

Handling Imbalance: class_weight

📊 Evaluation Metrics

The following metrics are used to evaluate fraud detection performance:

Accuracy

Precision & Recall

F1-Score

Confusion Matrix

ROC Curve & AUC Score

ROC-AUC is emphasized because accuracy is misleading for imbalanced datasets.

🧩 Workflow
<img width="1024" height="1536" alt="image" src="https://github.com/user-attachments/assets/c7b1fdd7-a29d-471b-8a53-9984f41999fb" />

📈 Results Summary

Using class_weight significantly improves recall for fraud detection

LeakyReLU performed slightly better in identifying rare fraud cases



