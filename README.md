Below is the **final README written fully in Markdown**.
You can **copy-paste it directly** into `README.md` — no extra formatting, no explanations.

---

# Arabic Sentiment Analysis & TF-IDF Search Engine 🇸🇦📊

An **end-to-end Arabic NLP pipeline** for **3-class sentiment analysis** and **semantic search**, built using **scikit-learn** and an **interactive Jupyter widget UI**.

This project cleans raw Arabic social media text, trains sentiment classifiers, builds a TF-IDF search index, and provides an intuitive search interface with sentiment filtering.

---

## 🎯 Project Overview

This repository demonstrates a complete Arabic NLP workflow:

1. **Text Preprocessing**

   * Emoji removal
   * Diacritic stripping
   * Orthographic normalization (أ/إ/آ → ا, ة → ه, ى → ي)

2. **Sentiment Classification**

   * 3-class sentiment modeling (Negative / Neutral / Positive)
   * Naïve Bayes and Linear SVM
   * Automatic best-model selection

3. **Semantic Search**

   * TF-IDF vectorization
   * Cosine similarity ranking
   * Optional sentiment filtering

4. **Interactive UI**

   * Jupyter widgets for live search
   * Adjustable result count and sentiment filter

Ideal for **Arabic NLP learning**, **research**, and **search engine demos**.

---

## ✨ Key Features

* Arabic-aware text normalization
* Unicode emoji and HTML removal
* Large-scale TF-IDF (up to **150K features**)
* Modular scikit-learn pipelines
* Sentiment-filtered semantic search
* Progress bars using `tqdm`
* Serializable models and indexes (`joblib`)

---

## 📋 Requirements

* pandas
* scikit-learn
* joblib
* matplotlib
* pyarabic
* openpyxl
* tqdm
* ipywidgets

Install dependencies:

```bash
pip install pandas scikit-learn joblib matplotlib pyarabic openpyxl tqdm ipywidgets
```

---

## 📁 Project Structure

```
.
├── ADArabic-3labels-50016.csv      # Sentiment training dataset
├── 5olatt3.xlsx                   # Search corpus
├── tf_idf.py                      # Main notebook script
├── best_sentiment_model.joblib    # Saved best classifier
├── ADArabic_cleaned.csv            # Cleaned training data
├── 5olatt3_sentiment.xlsx          # Corpus with predicted sentiment
├── tfidf_search_index.joblib       # TF-IDF search index
└── README.md
```

---

## 🚀 How to Run

### 1. Prepare the Data

Place the following files in the working directory (or upload to Google Colab):

* `ADArabic-3labels-50016.csv`
* `5olatt3.xlsx`

---

### 2. Run the Notebook in Order

Execute notebook sections sequentially:

1. Imports & Setup
2. Load Training Data
3. Arabic Text Cleaning
4. Train Sentiment Models
5. Evaluate & Save Best Model
6. Label Search Corpus
7. Build TF-IDF Index
8. Launch Interactive Search UI

---

### 3. Use the Search Interface

An interactive widget appears at the end of the notebook.
Enter an Arabic query, select sentiment, and view ranked results instantly.

---

## 🧠 Implementation Details

### Text Preprocessing Pipeline

* Remove emojis and Unicode symbols
* Strip HTML tags
* Keep Arabic letters only
* Remove diacritics
* Normalize characters:

  * أ / إ / آ → ا
  * ة → ه
  * ى → ي
  * Reduce repeated letters
* Normalize whitespace

---

### TF-IDF Vectorizer

* Vocabulary size: up to **150,000**
* Word unigrams + bigrams
* Sublinear term frequency scaling

---

### Sentiment Models

| Model       | Classifier    | Parameters  | Notes         |
| ----------- | ------------- | ----------- | ------------- |
| Naïve Bayes | MultinomialNB | alpha = 0.2 | Fast baseline |
| SVM         | LinearSVC     | C = 0.5     | Best accuracy |

The best model is selected automatically using validation accuracy.

---

### Search Index Structure

* TF-IDF sparse matrix
* Fitted vectorizer
* Post IDs
* Predicted sentiment labels
* Original post texts

**Search Flow**:

1. Vectorize query
2. Compute cosine similarity
3. Apply sentiment filter
4. Return top-N ranked results

---

## 📊 Expected Results

### Sentiment Accuracy (Typical)

| Model       | Validation | Test |
| ----------- | ---------- | ---- |
| Naïve Bayes | ~78%       | ~77% |
| Linear SVM  | ~82%       | ~81% |

---

### Search Example

**Query:** ازمة الماء
**Sentiment:** Negative

```
👎 0.74  ازمة الماء الشديدة في المناطق الجنوبية...
👎 0.66  انقطاع الماء يزيد من معاناة السكان...
```

---

## 🧩 Interactive UI Components

* Text box for Arabic queries
* Dropdown for sentiment filtering
* Slider for number of results
* Search button

Each result displays:

* Post ID
* Sentiment emoji (👎 😐 👍)
* Similarity score
* Text snippet

---

## 💾 Saving & Loading

All artifacts are saved automatically:

* Sentiment model
* Cleaned datasets
* TF-IDF search index

Reload at any time for inference or deployment.

---

## 📖 Datasets

### Sentiment Dataset

* File: `ADArabic-3labels-50016.csv`
* Size: ~50K samples
* Labels:

  * 0 → Negative
  * 1 → Neutral
  * 2 → Positive

### Search Corpus

* File: `5olatt3.xlsx`
* Auto-labeled using the trained sentiment model

---

## 🔧 Customization

| Parameter    | Description         |
| ------------ | ------------------- |
| max_features | Vocabulary size     |
| ngram_range  | Token granularity   |
| C            | SVM regularization  |
| alpha        | NB smoothing        |
| top_n        | Search result count |

---

## 🎓 Educational Value

* Arabic NLP preprocessing techniques
* Scikit-learn text pipelines
* TF-IDF and cosine similarity
* Sentiment-aware search systems
* Interactive machine learning demos

---

## ⚠️ Notes

* Large vocabularies require high memory (~500MB RAM)
* Reduce `max_features` on limited hardware
* Widgets work natively in Google Colab
* `random_state=42` used for reproducibility

---

## 🤝 Future Work

* Semantic reranking with AraBERT / MARBERT
* REST API deployment (FastAPI / Flask)
* Scalable indexing with FAISS or Annoy
* Hyperparameter tuning with GridSearchCV

---

**Built for Arabic NLP students, researchers, and social media analysts** 🚀
