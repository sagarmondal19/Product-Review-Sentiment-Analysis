Product Review Sentiment Analysis

Project Overview

This project uses Machine Learning and Natural Language Processing (NLP) to classify product reviews as Positive or Negative.

Objectives

- Load and clean product review text.
- Convert text into numerical features using TF-IDF.
- Split data into training and testing sets.
- Train a Logistic Regression classification model.
- Predict sentiment for new product reviews.
- Evaluate model performance using Accuracy and F1-score.

Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Google Colab
- TF-IDF Vectorization
- Logistic Regression

Dataset

The project uses the Amazon product reviews subset from the UCI Sentiment Labelled Sentences Dataset.

Dataset: https://archive.ics.uci.edu/dataset/331/sentiment+labelled+sentences

After cleaning and removing duplicates, 990 original reviews remained. Additional labelled examples were added to the training data to improve model learning.

Model Performance

- Test accuracy: 81.31%
- Positive-class F1-score: 0.8083
- Macro F1-score: 0.81
- Test samples: 198

Project Files

- "Product_Review_Sentiment_Analysis.ipynb" – Complete project notebook.
- "sentiment_model.pkl" – Trained Logistic Regression model.
- "tfidf_vectorizer.pkl" – Saved TF-IDF vectorizer.
- "requirements.txt" – Required Python libraries.

How to Run

Install the dependencies:

pip install -r requirements.txt

Open the notebook in Google Colab or Jupyter Notebook and run the cells.

Sample Predictions

Product Review| Predicted Sentiment
This product is amazing and works perfectly| Positive
Very bad quality and waste of money| Negative
The product stopped working after one day| Negative

Limitations

This model was trained on a relatively small dataset. Predictions may not always be accurate for unfamiliar products, sarcasm, or complex reviews.

Author

Sagar Mondal
