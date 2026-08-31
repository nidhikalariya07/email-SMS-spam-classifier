# email-SMS-spam-classifier


📧 Email/SMS Spam Classifier

A machine learning-based classifier that detects spam messages in emails and SMS texts, helping users filter out unwanted or malicious content.

🔍 Overview

This project uses Natural Language Processing (NLP) and machine learning techniques to classify messages as Spam or Ham (Not Spam). It processes raw text data, extracts meaningful features, and applies a trained model to make accurate predictions.

✨ Features
Preprocesses raw text (lowercasing, removing punctuation/stopwords, stemming/lemmatization)
Converts text to numerical features using techniques like TF-IDF / Bag of Words
Trains and evaluates multiple ML models (e.g., Naive Bayes, Logistic Regression, SVM)
Achieves high accuracy in distinguishing spam from legitimate messages
Simple interface to test custom messages in real time

🛠️ Tech Stack

Language: Python

Libraries: scikit-learn, pandas, numpy, NLTK

Model: [e.g., Multinomial Naive Bayes]

Interface (optional): Streamlit / Flask for a web demo
