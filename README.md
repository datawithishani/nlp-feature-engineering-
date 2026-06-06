# nlp-feature-engineering-
End-to-end NLP project featuring trigram language modeling, sentiment-aware text analysis, TF-IDF feature engineering, and semantic similarity detection.
# Reddit Comment Analysis using NLP, Language Modeling, and TF-IDF

## Project Overview

This project explores Natural Language Processing (NLP) techniques for language modeling, text preprocessing, feature extraction, and semantic similarity analysis using a Reddit comments dataset. The objective is to understand textual patterns, evaluate sentence probabilities using statistical language models, and analyze word relationships through vector-based representations.

## Dataset

The project utilizes the Reddit_Data.csv dataset, which contains Reddit comments along with sentiment labels. The dataset serves as the training corpus for language modeling and text analysis tasks.

## Objectives

### Part I: Trigram Language Modeling

A probabilistic trigram language model was developed to estimate the likelihood of sentences based on patterns learned from Reddit comments. The model evaluates and compares the probability of two candidate sentences to determine which sentence is more relevant to the training corpus.

Test Sentences:

* "Having the best day ever with amazing friends!"
* "Feeling so frustrated with everything going wrong today."

The sentence with the higher probability score is considered more consistent with the language patterns observed in the Reddit dataset.

### Part II: Text Preprocessing and Feature Engineering

A complete NLP preprocessing pipeline was implemented to improve text quality and prepare the data for analysis:

* Tokenization
* Lowercasing
* Stop Word Removal
* Stemming
* Lemmatization

### Feature Extraction using TF-IDF

The cleaned text was transformed into numerical feature vectors using TF-IDF (Term Frequency–Inverse Document Frequency). This approach highlights important words while reducing the influence of common terms.

### Similarity Analysis

Word similarity was measured using TF-IDF vector representations and cosine similarity. The two most similar words were identified based on their vector proximity within the feature space.

### Visualization

Principal Component Analysis (PCA) was applied to reduce the high-dimensional TF-IDF vectors into a two-dimensional space, enabling visualization of semantic relationships between words.

## Technologies Used

* Python
* NLTK
* Pandas
* NumPy
* Scikit-learn
* TF-IDF Vectorization
* Cosine Similarity
* PCA
* Matplotlib
* Seaborn

## Key Learning Outcomes

* Statistical Language Modeling using Trigrams
* NLP Text Preprocessing Techniques
* Feature Extraction using TF-IDF
* Semantic Similarity Analysis
* Dimensionality Reduction using PCA
* Text Mining and Natural Language Understanding

## Applications

* Sentiment Analysis
* Text Classification
* Search and Recommendation Systems
* Chatbots and Conversational AI
* Language Understanding Systems
