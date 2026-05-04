# Project-Email-SMS-Spam-Classification-Using-TensorFlow
# Email/SMS Spam Classification Using TensorFlow 📩

An end-to-end Natural Language Processing (NLP) deep learning model built to classify incoming messages as either "Spam" or "Ham" (Legitimate). 

## 🧠 The Objective
Traditional keyword-based spam filters are easily bypassed. This project leverages a neural network to understand the sequential context of words in a message, providing a much higher accuracy rate for detecting malicious or spam content.

## ⚙️ Tech Stack
* **Language:** Python
* **Deep Learning Framework:** TensorFlow / Keras
* **Data Manipulation:** Pandas, NumPy
* **Text Preprocessing:** Scikit-Learn (TF-IDF / CountVectorizer), NLTK

## 📊 Model Architecture & Process
1. **Data Preprocessing:** Cleaned the text data by removing stop words, punctuation, and applying tokenization/padding to convert text sequences into numerical tensors.
2. **Model Build:** Designed a Sequential neural network in TensorFlow (including Embedding layers and Dense layers) to process the sequential text data.
3. **Evaluation:** The model was trained and validated on a dataset.

## 🚀 Key Results
* Achieved an overall classification accuracy of **86.55%** on the unseen testing data.
* Successfully minimized training and validation loss (dropping to 0.2965), demonstrating stable learning without overfitting the dataset.

## 💻 How to Run
1. Clone this repository.
2. Install the required dependencies: `pip install tensorflow pandas numpy scikit-learn`
3. Run the Jupyter Notebook to view the training process and test custom text inputs.
