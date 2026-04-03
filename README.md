# Sentiment-Analysis-using-Twitter-Dataset
# Twitter Sentiment Analysis

## Overview

This project performs sentiment analysis on tweets using a machine learning approach. It classifies tweets into Positive, Negative, and Neutral categories.

## Features

* Text preprocessing (cleaning, stopword removal)
* TF-IDF feature extraction
* Logistic Regression classifier
* Multi-class sentiment classification

## Tech Stack

* Python
* Scikit-learn
* Pandas, NumPy
* NLTK

## Dataset

Twitter dataset (twitter_training.csv) containing tweet text, entity, and sentiment labels from kaggle

## Model

* TF-IDF Vectorizer (max_features=5000)
* Logistic Regression

## Results

* Good classification performance on test data
* Handles Positive, Negative, Neutral sentiments

## How to Run

1. Install dependencies:
   pip install nltk scikit-learn pandas
2. Place dataset file in project folder
3. Run the notebook

## Output

* Accuracy score
* Classification report
* Predictions on sample tweets

## Future Improvements

* Use BERT or SBERT for better accuracy
* Add real-time tweet analysis
* Deploy as a web application
