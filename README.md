# Social Media Sentiment Analysis: A Comparative Study

This repository contains the research manuscript for a comparative analysis of machine learning performance on informal, noisy social media data.

## Abstract
The study of sentiment analysis of content on social media apps has emerged as a critical tool for understanding public opinion at a
massive scale. Our paper presents to you a comparative study of five classical machine learning algorithms - Logistic Regression,
Random Forest, XGBoost, K-Nearest Neighbours (KNN), and Gradient Boosting, applied to sentiment classification across six publicly
available datasets covering app reviews, YouTube comments, Twitter posts, emoji sequences, hate speech, and toxic content. Using
TF-IDF vectorisation, we benchmark each model on Accuracy, Precision, Recall, F1-Score, and AUC-ROC. Logistic Regression proved
most reliable on structured, linearly separable text, whereas XGBoost outperformed others on informal, noisy Twitter content. The
Emoji Classification Dataset exposed fundamental limitations of bag of words features, and the Twitter Toxicity Dataset highlighted the
danger of relying solely on accuracy for imbalanced classes. The study concludes with recommendations for algorithm selection in
future work.

## Methodology
* **Algorithms Evaluated:** XGBoost, Random Forest, SVM, Naive Bayes, and Logistic Regression.
* **Datasets:** 6 diverse social media datasets focusing on informal text.
* **Evaluation Metrics:** TF-IDF Vectorization, AUC-ROC Curves, and F1-Score.

## Supervision
Research conducted under the guidance of **Dr. Jayanta Mondal**, KIIT University.

## Files
* [Social_Media_Sentiment_Analysis_Research_Paper.pdf](Social_Media_Sentiment_Analysis_Research_Paper.pdf) - Full Research Manuscript

## Contributors
* Tanvi Singh (@tanvisingh-10)
* Tanisha Mondal
* Pooja Mahato
* Poulomi Paul
* Anoop Kumar
* Anshuman Banerjee
