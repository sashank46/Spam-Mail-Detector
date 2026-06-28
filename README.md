# Spam-Mail-Detector

## Objective

The objective of this project is to classify email or SMS messages as either Spam or Ham (Not Spam) using Natural Language Processing (NLP) and Machine Learning.

## Dataset

SMS Spam Collection Dataset

Dataset Columns:

* Label (Spam/Ham)
* Message

## Technologies Used

* Python
* Pandas
* Scikit-learn

## Machine Learning Algorithm

* Multinomial Naive Bayes

## Text Preprocessing

* Convert text to lowercase
* Remove stop words
* Convert text into numerical form using TF-IDF Vectorizer

## Steps Performed

1. Loaded the dataset.
2. Cleaned and prepared the text data.
3. Converted messages into TF-IDF features.
4. Split the dataset into training and testing sets.
5. Trained the Naive Bayes classifier.
6. Predicted whether messages are Spam or Ham.
7. Evaluated the model using:

   * Accuracy
   * Precision
   * Recall
   * F1 Score
   * Confusion Matrix

## Output

The model successfully classifies incoming messages as Spam or Ham.

## Skills Learned

* Natural Language Processing
* Text Feature Extraction
* Machine Learning Classification
* Model Evaluation
