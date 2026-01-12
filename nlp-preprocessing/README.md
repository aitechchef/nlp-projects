# NLP Preprocessing & Text Representation

## Overview
This directory contains hands-on implementations of core natural language processing (NLP) preprocessing and representation techniques. These steps form the foundation of all downstream NLP models, including sentiment analysis, sequence modeling, and deep learning–based text classification.

Each notebook focuses on a single concept and demonstrates how raw text is progressively transformed into structured numerical representations suitable for machine learning.

---

## Project Structure & Techniques

### 01. Tokenization
**File:** `01_tokenization.ipynb`

- Splits raw text into words, subwords, or tokens
- Handles punctuation, casing, and special characters
- Serves as the first step in all NLP pipelines

**Key Concepts:**
- Word and sentence tokenization
- Vocabulary construction
- Text normalization

---

### 02. Text Analysis
**File:** `02_text_analysis.ipynb`

- Analyzes text characteristics such as word frequency and length
- Identifies common patterns and noise in raw text
- Supports informed preprocessing decisions

**Key Concepts:**
- Frequency distributions
- Stopword analysis
- Dataset diagnostics

---

### 03. Stemming
**File:** `03_stemming.ipynb`

- Reduces words to their root forms using heuristic rules
- Improves vocabulary compactness at the cost of semantic precision

**Key Concepts:**
- Morphological normalization
- Porter and rule-based stemmers
- Tradeoffs between simplicity and meaning loss

---

### 04. Lemmatization
**File:** `04_lemmatization.ipynb`

- Converts words to their dictionary base forms using linguistic rules
- Preserves semantic meaning better than stemming

**Key Concepts:**
- Part-of-speech tagging
- Linguistically informed normalization
- Improved feature quality

---

### 05. Sentence Similarity
**File:** `05_sentence_similarity.ipynb`

- Measures semantic similarity between sentences
- Demonstrates vector-based comparison techniques

**Key Concepts:**
- Cosine similarity
- Vector space representations
- Semantic distance metrics

---

### 06. Word Embeddings (Word2Vec)
**File:** `06_word2vec.ipynb`

- Trains distributed word representations using Word2Vec
- Captures semantic and syntactic relationships between words
- Enables dense vector representations for downstream models

**Key Concepts:**
- Continuous bag-of-words (CBOW)
- Skip-gram models
- Embedding-based text representation

---

## Tools & Technologies

- Python
- Jupyter Notebook
- nltk
- scikit-learn
- NumPy
- Gensim

---

## Purpose

These notebooks demonstrate practical experience with:
- Text preprocessing pipelines
- Linguistic normalization techniques
- Vector-based semantic representation
- Preparing NLP data for machine learning and deep learning models

This preprocessing work supports downstream projects in sentiment analysis and sequence modeling.

