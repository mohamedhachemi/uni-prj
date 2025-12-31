Project Report: Sentiment-Aware Search 
Engine for Algerian Dialect
Subject: Information Retrieval & NLP Project


1. Project Overview

We developed an intelligent search engine tailored for Algerian social media content. Traditional 
search engines can retrieve keywords but often miss emotional context. Our system:
• Retrieves relevant posts about topics like “water crisis” or “football”
• Detects community sentiment: Positive, Negative, or Neutral
The system combines TF-IDF for information retrieval with a Machine Learning classifier for 
sentiment analysis.


2. The Data Challenge

Algerian Dialect (Darija) resources are scarce and often unstructured. To address this, we used 
the DzSentiA dataset, which provided labeled sentiment data for training our model.
• Data Source: DzSentiA Dataset


3. Methodology & Implementation

3.1 Tokenization and Normalization (Stemming)
Handling Algerian dialect is tricky due to spelling variations. Instead of standard Arabic 
stemmers, we built a custom normalization pipeline:
• Noise Removal: Remove emojis, hashtags, special characters using regex
• Normalization/Stemming: Standardize text with pyarabic
• Character Unification: Convert different Alef forms ا( → آ ,إ ,أ)
• Repetition Removal: Reduce repeated letters (e.g., “hhhh” → “h”)
• Tashkeel Removal: Strip diacritics using araby.strip_tashkeel
• The code uses TfidfVectorizer from scikit-learn with specific parameters

    3.2 Implementing the Inverted Index

    To make searches fast:
    • Build TF-IDF matrix (scikit-learn)
    o Rows: Documents (social media posts)
    o Columns: Vocabulary (unique words)
    o Values: TF-IDF scores (importance of word in document)
    • Save index using joblib for instant access

    3.3 The Search Function
    Search works in three steps:

    1. Query Processing: Clean and normalize user query
    2. Vectorization: Convert query into TF-IDF vector
    3. Similarity Calculation: Compute cosine similarity between query and all posts
o Score 1.0: Perfect match
o Score 0.0: No relevance
• Results are sorted and filtered by sentiment (Positive, Negative, Neutral)
• Displays the results with an emoji ( , , or )
