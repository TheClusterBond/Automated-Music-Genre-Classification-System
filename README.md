# 🎵 Automated Music Genre Classification System

**Course Project – CS F320: Foundations of Data Science, BITS Pilani**

## 1. 📌 Project Overview

This project builds an **end-to-end machine learning pipeline** for automatically classifying music tracks into genres using the **GTZAN dataset**.

It combines **classical ML models + deep learning (CNN)** and integrates **model interpretability using LIME**, making predictions not just accurate—but also explainable.

---

## 2. 🎯 Objectives

1. Build multiple ML models for genre classification
2. Compare performance across algorithms
3. Introduce **interpretability** in predictions using LIME
4. Understand feature-based vs deep learning approaches

---

## 3. 🎼 Supported Genres

The system classifies tracks into 10 genres:

* Rock
* Pop
* Jazz
* Hip-Hop
* Classical
* Blues
* Country
* Disco
* Metal
* Reggae

---

## 4. 🧠 Models Implemented

### 4.1 Classical Machine Learning Models

1. **K-Nearest Neighbors (KNN)**

   * Simple distance-based classification
   * Works well on structured audio features

2. **Random Forest**

   * Ensemble learning method
   * Handles feature importance effectively

3. **Support Vector Machine (SVM)**

   * Strong performance in high-dimensional feature spaces
   * Effective decision boundaries

---

### 4.2 Deep Learning Model

4. **Convolutional Neural Network (CNN)**

   * Learns patterns directly from audio representations (e.g., spectrograms)
   * Captures temporal + frequency features
   * Typically outperforms classical models

---

## 5. 🔍 Model Explainability (LIME)

One of the strongest aspects of this project is the use of:

**LIME (Local Interpretable Model-agnostic Explanations)**

It helps answer:

* *Why was this song classified as Jazz?*
* *Which features influenced the prediction most?*

👉 This makes the system **transparent and trustworthy**, especially important in real-world ML systems.

---

## 6. 📂 Dataset

* **Dataset Used:** GTZAN Music Genre Classification Dataset
* **Source:** Kaggle
* **Size:** 1000 audio tracks (10 genres × 100 each)

🔗 Download here:
[https://www.kaggle.com/datasets/andradaolteanu/gtzan-dataset-music-genre-classification](https://www.kaggle.com/datasets/andradaolteanu/gtzan-dataset-music-genre-classification)

---

## 7. ⚙️ Project Pipeline

1. **Data Collection**

   * Load GTZAN dataset

2. **Feature Extraction**

   * MFCCs (Mel-Frequency Cepstral Coefficients)
   * Spectral features
   * Zero-crossing rate

3. **Data Preprocessing**

   * Normalization
   * Train-test split

4. **Model Training**

   * Train KNN, RF, SVM, CNN

5. **Evaluation**

   * Accuracy comparison
   * Model performance benchmarking

6. **Interpretability**

   * Apply LIME for prediction explanations

---

## 8. 🚀 How to Run the Project

### Step 1: Clone the Repository

```bash
git clone https://github.com/GeneralIroh04/Course-Project-CS-F320-Foundations-of-Data-Science-BITS-Pilani-.git
cd Course-Project-CS-F320-Foundations-of-Data-Science-BITS-Pilani-
```

---

### Step 2: Download Dataset

1. Download GTZAN dataset from Kaggle
2. Extract the ZIP file
3. Upload the dataset to **Google Drive**

---

### Step 3: Run the Code

1. Open **Google Colab / Jupyter Notebook**
2. Mount Google Drive
3. Run the notebooks sequentially

---

## 9. 📊 Key Highlights

1. Combines **multiple ML paradigms** (distance-based, ensemble, margin-based, deep learning)
2. Integrates **interpretability (LIME)** — a major plus for interviews
3. Demonstrates **end-to-end ML pipeline skills**
4. Strong example of **applied data science in audio domain**

---

## 10. 🛠️ Tech Stack

* Python
* Scikit-learn
* TensorFlow / Keras
* Librosa (audio processing)
* NumPy, Pandas
* Matplotlib / Seaborn
* LIME

---

## 11. 📌 Future Improvements

1. Use larger datasets (e.g., FMA dataset)
2. Improve CNN architecture (e.g., ResNet-based audio models)
3. Deploy as a web app (Streamlit)
4. Real-time audio classification
