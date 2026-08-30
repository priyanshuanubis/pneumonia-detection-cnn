# Pneumonia Detection using Convolutional Neural Networks (CNN)

**Author:** Priyanshu  
**Student Email:** [24f2008980@ds.study.iitm.ac.in](mailto:24f2008980@ds.study.iitm.ac.in)  

---

## 📌 Project Overview
This project implements an end-to-end Convolutional Neural Network (CNN) to classify chest X-ray images as **Normal** or **Pneumonia** using deep learning techniques.

The model is built using TensorFlow/Keras and trained on a real-world medical imaging dataset. The project demonstrates the complete workflow from dataset loading to model evaluation.

---

## 🎯 Problem Statement
Pneumonia is a serious respiratory disease that requires timely diagnosis. Manual interpretation of chest X-rays can be time-consuming and requires expert radiologists. This project aims to automate pneumonia detection using Convolutional Neural Networks to assist in medical image analysis.

---

## 🛠️ Approach & Architecture
- Designed a deep CNN architecture using `Conv2D`, `MaxPooling2D`, `Dropout`, and `Dense` layers.
- Applied image preprocessing and data augmentation to improve model generalization.
- Trained the model for binary classification using sigmoid activation and binary cross-entropy loss.
- Evaluated model performance using accuracy, confusion matrix, precision, recall, and F1-score.

---

## 📊 Dataset Information
- **Source:** Kaggle – Chest X-Ray Images (Pneumonia)
- **Classes:** Normal, Pneumonia
- **Image Type:** Chest X-ray images (JPEG)
- **Acquisition:** Downloaded programmatically via Kaggle API inside the Jupyter Notebook.

---

## 💻 Tech Stack & Requirements
- **Language:** Python 3.x
- **Deep Learning Framework:** TensorFlow / Keras
- **Libraries:** NumPy, Matplotlib, Scikit-learn
- **Environment:** Google Colab / Local Jupyter Notebook
- **Dataset API:** Kaggle API

---

## 🚀 How to Run

1. **Clone the Repository:**
   ```bash
   git clone https://github.com/priyanshuanubis/pneumonia-detection-cnn.git
   cd pneumonia-detection-cnn
   ```

2. **Install Dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

3. **Run the Notebook:**
   - Open `Pneumonia_Detection_using_CNN.ipynb` in Google Colab or Jupyter Lab/Notebook.
   - Configure Kaggle API credentials (`kaggle.json`).
   - Execute all cells sequentially to download the dataset, train the CNN model, and evaluate performance.

> ⚡ *Note: GPU acceleration (e.g., T4 on Google Colab) is recommended for faster training.*

---

## 📈 Results
The CNN model successfully learns discriminative features from chest X-ray images, achieving high classification accuracy and demonstrating the potential of deep learning in automated medical diagnostic assistance.

---

## 👤 Author Details
- **Name:** Priyanshu
- **Student Email:** [24f2008980@ds.study.iitm.ac.in](mailto:24f2008980@ds.study.iitm.ac.in)
