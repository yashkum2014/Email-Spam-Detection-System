# 📧 Email Spam Detection System

An email spam classification system built using Natural Language Processing (NLP) and Machine Learning.  
The project uses TF-IDF for feature extraction and Logistic Regression for classification to identify whether an email is **Spam** or **Ham (Not Spam)**.

---

## 🚀 Project Overview

This project implements a classical NLP pipeline to detect spam emails.  
Email text is transformed into numerical features using TF-IDF, followed by classification using Logistic Regression.

The system can predict custom email inputs and evaluate performance on a test dataset.

---

## ✨ Features

- Text preprocessing and vectorization using TF-IDF  
- Binary classification (Spam / Ham)  
- Logistic Regression model  
- Accuracy and precision evaluation  
- Custom email prediction support  
- Simple and lightweight ML pipeline  

---

## 🧠 Tech Stack

- Python  
- Pandas  
- NumPy  
- scikit-learn  
- Google Colab  

---

## 📊 Model Details

- Feature Extraction: TF-IDF Vectorizer  
- Classifier: Logistic Regression  
- Task: Binary Text Classification (Spam vs Ham)

---

## 📁 Project Structure
```bash
Email-Spam-Detection-System/
│
├── data/
│ └── mail_data.csv # Dataset
│
├── notebook/
│ └── spam_detection.ipynb # Training + evaluation notebook
│
├── src/
│ └── spam_predict.py # Optional prediction script (if added)
│
├── requirements.txt # Dependencies
├── .gitignore
└── README.md
```

---

## ⚙️ Installation

### 1. Clone the repository

```bash
git clone https://github.com/your-username/Email-Spam-Detection-System.git
cd Email-Spam-Detection-System
```

### 2. Install dependencies
```bash
pip install -r requirements.txt
```
### ▶️ Run Notebook

Open Jupyter Notebook:

jupyter notebook

Then open:

notebook/spam_detection.ipynb

Run all cells to train and evaluate the model.

### 🧪 Sample Prediction

You can test custom emails inside the notebook:

input_mail = ["Congratulations! You have won a prize"]

The model will classify it as:

Spam

Ham

### 📌 Notes

TF-IDF converts raw email text into numerical vectors.

Logistic Regression is used for fast and interpretable classification.

This project demonstrates a complete NLP ML pipeline.
