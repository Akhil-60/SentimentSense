# SentimentSense — Product Review Sentiment Analyzer

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![NLTK](https://img.shields.io/badge/NLTK-154F5B?style=flat-square)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-2C3E50?style=flat-square)

A machine learning project that classifies product reviews as **positive**, **negative**, or
**neutral** by training and comparing multiple classification models.

---

## Overview

SentimentSense trains and evaluates sentiment-classification models on a large review dataset. The
focus is on a clean NLP preprocessing pipeline and a fair comparison of multiple algorithms to find
the best performer.

- **88% accuracy** on review classification.
- Trained on **100,000 reviews** with a full NLTK preprocessing pipeline.
- Compared **Naive Bayes, SVM, and Logistic Regression**, selecting the best model by F1-score.

---

## Features

- Text-preprocessing pipeline: tokenization, stopword removal, and TF-IDF vectorization.
- Multi-model training and comparison.
- Model selection based on F1-score evaluation.

---

## Tech Stack

| Category | Tools |
| :--- | :--- |
| Language | Python |
| ML | scikit-learn (Naive Bayes, SVM, Logistic Regression) |
| NLP | NLTK (tokenization, stopwords, TF-IDF) |
| Data | Pandas, NumPy |
| Visualization | Matplotlib |

---

## Getting Started

### 1. Clone the repository
```bash
git clone https://github.com/Akhil-60/SentimentSense.git
cd SentimentSense
```

### 2. Install dependencies
```bash
pip install -r requirements.txt
```

### 3. Run the training
Open and run the training notebook/script to preprocess the data, train the models, and view the
evaluation results.

---

## How It Works

1. **Preprocessing** — review text is cleaned and tokenized; stopwords are removed and the text is
   vectorized using TF-IDF.
2. **Modeling** — Naive Bayes, SVM, and Logistic Regression are trained on the processed data.
3. **Evaluation & Selection** — models are compared on F1-score, and the best performer is selected.

---

## Results

| Model | Evaluation Metric |
| :--- | :--- |
| Naive Bayes | F1-score |
| Logistic Regression | F1-score |
| SVM | F1-score |

Best accuracy achieved: **88%**.

---

## Project Structure

```
SentimentSense/
├── sentiment_analysis.ipynb   # Preprocessing, training & evaluation
├── data/                      # Dataset
├── models/                    # Saved model (optional)
├── requirements.txt           # Dependencies
└── README.md
```
> Adjust the file names above to match your actual project files.

---

## Author

**Akhil Kumar**
[GitHub](https://github.com/Akhil-60) · [LinkedIn](https://linkedin.com/in/akhil-kumar-28ba42412) · akhilanchal1234@gmail.com

---

## License

This project is licensed under the MIT License.
