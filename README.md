# NLP and Sentiment Analysis

A natural language processing project covering text preprocessing, tokenization, linguistic features, and sentiment/emotion analysis.

## Overview

This repository combines two related notebooks:

- NLP fundamentals: sentence tokenization, word tokenization, stopword removal, stemming, and lemmatization.
- Sentiment analysis: text emotion/sentiment classification workflow.

It is intended as a clean portfolio project for foundational NLP skills.

## What It Demonstrates

- Text cleaning and preprocessing
- Tokenization with NLTK
- Stopword handling
- Stemming and lemmatization
- Sentiment/emotion analysis concepts
- Notebook-based NLP experimentation

## Project Structure

```text
notebooks/
  nlp_fundamentals.ipynb
  sentiment_analysis.ipynb
data/
  README.md
requirements.txt
README.md
```

## Setup

```bash
python -m venv .venv
.venv\Scripts\activate
python -m pip install --upgrade pip
pip install -r requirements.txt
```

On macOS/Linux:

```bash
source .venv/bin/activate
```

## Run

```bash
jupyter notebook notebooks/nlp_fundamentals.ipynb
jupyter notebook notebooks/sentiment_analysis.ipynb
```

## Notes

The notebooks may download NLTK resources such as `punkt`, `stopwords`, and `wordnet`. If running in a restricted environment, download those resources before executing the notebooks.

## Next Improvements

- Convert preprocessing steps into reusable Python modules.
- Add a labeled sentiment dataset.
- Compare rule-based, classical ML, and transformer-based sentiment models.
- Add evaluation metrics and confusion matrices.
