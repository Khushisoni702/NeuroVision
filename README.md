# NeuroVision 🧠

## AI-Powered Brain Tumor Classification using Deep Learning and Explainable AI

NeuroVision is an AI-powered medical imaging system designed to classify brain tumors from MRI scans using Deep Learning and Explainable Artificial Intelligence (XAI).

The project leverages a fine-tuned MobileNetV2 architecture to automatically identify different categories of brain tumors while providing visual explanations through Grad-CAM heatmap visualizations for enhanced interpretability and transparency.

---

## Project Overview

Brain tumors are among the most critical neurological conditions requiring early and accurate diagnosis.

NeuroVision aims to assist in automated MRI image analysis by classifying brain scans into clinically relevant categories while enabling visualization of tumor regions that influence model predictions.

The system combines transfer learning, fine-tuning, and Explainable AI techniques to achieve robust classification performance.

---

## Features

* Brain Tumor Classification from MRI Images
* MobileNetV2 Transfer Learning Architecture
* Fine-Tuning for Enhanced Performance
* Four-Class MRI Classification
* Grad-CAM Heatmap Visualization
* Automated Tumor Region Localization
* TensorFlow/Keras-Based Implementation
* Explainable AI for Model Transparency

---

## Model Performance

### Experimental Results

| Parameter               | Result             |
| ----------------------- | ------------------ |
| Deep Learning Model     | MobileNetV2        |
| Training Accuracy       | 96.54%             |
| Validation Accuracy     | 91.94%             |
| Classes                 | 4                  |
| Framework               | TensorFlow & Keras |
| Development Environment | Google Colab       |
| Explainability Method   | Grad-CAM           |

The trained MobileNetV2 model achieved strong classification performance while maintaining interpretability through Grad-CAM visualizations, enabling better understanding of model predictions.

---

## Dataset

The model was trained using the Brain Tumor MRI Dataset available on Kaggle.

Dataset:

https://www.kaggle.com/datasets/masoudnickparvar/brain-tumor-mri-dataset

---

## Tumor Categories

| Class           | Description                         |
| --------------- | ----------------------------------- |
| Glioma          | Tumor originating from glial cells  |
| Meningioma      | Tumor arising from the meninges     |
| Pituitary Tumor | Tumor affecting the pituitary gland |
| No Tumor        | Healthy MRI scan                    |

---

## Technology Stack

* Python
* Google Colab
* TensorFlow
* Keras
* MobileNetV2
* NumPy
* OpenCV
* Matplotlib
* Scikit-Learn
* Grad-CAM
* Jupyter Notebook

---

## Workflow

1. Dataset Collection
2. Data Preprocessing
3. MRI Image Augmentation
4. MobileNetV2 Transfer Learning
5. Fine-Tuning
6. Model Training
7. Model Evaluation
8. Grad-CAM Visualization
9. Prediction and Interpretation

---

## Explainable AI (Grad-CAM)

Grad-CAM (Gradient-weighted Class Activation Mapping) is utilized to generate heatmaps highlighting regions of MRI scans that contribute most significantly to model predictions.

This improves transparency and provides visual evidence supporting classification decisions, making the model more interpretable and trustworthy.

---

## License

This project is intended for educational, research, and portfolio demonstration purposes.

