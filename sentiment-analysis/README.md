# Sentiment Analysis with NLP

## Overview
This project implements an end-to-end sentiment analysis pipeline using both rule-based and deep learning approaches. It is structured to demonstrate how sentiment models evolve from simple lexicon-based baselines to trainable neural networks, with an emphasis on reproducibility, evaluation, and model comparison.

The workflow mirrors real-world ML development: exploring data, establishing baselines, training models, and evaluating performance.

---

## Project Structure & Workflow

### 01. CNN-Based Text Classification
**File:** `01_cnn_text_classification.ipynb`

- Implements a convolutional neural network for text classification
- Learns local n-gram patterns using convolutional filters
- Demonstrates an alternative to recurrent models for NLP tasks

**Key Concepts:**
- Text embeddings
- Convolution and pooling for feature extraction
- Neural network–based sentiment classification

---

### 02. Data Exploration
**File:** `02_data_exploration.ipynb`

- Examines dataset structure, class distribution, and text length
- Identifies patterns and potential sources of bias
- Informs preprocessing and model design decisions

**Key Concepts:**
- Exploratory data analysis (EDA)
- Distribution analysis
- Dataset diagnostics

---

### 03. Baseline Lexicon Model
**File:** `03_baseline_lexicon_model.ipynb`

- Implements a rule-based sentiment classifier using a lexical approach
- Serves as a performance baseline prior to model training
- Highlights the limitations of static sentiment scoring

**Key Concepts:**
- Lexicon-based sentiment analysis
- Baseline model benchmarking
- Precision vs. recall tradeoffs

---

### 04. Model Training
**File:** `04_model_training.ipynb`

- Trains supervised sentiment models using vectorized text features
- Applies preprocessing and feature engineering techniques
- Optimizes model performance through iterative experimentation

**Key Concepts:**
- Feature engineering (tokenization, vectorization)
- Model optimization
- Training/validation splits

---

### 05. Evaluation
**File:** `05_evaluation.ipynb`

- Evaluates trained models using accuracy and loss metrics
- Compares baseline and learned models
- Visualizes performance trends and generalization behavior

**Key Concepts:**
- Model evaluation and comparison
- Overfitting vs. generalization
- Interpreting training metrics

---

## Tools & Technologies

- Python
- Jupyter Notebook
- scikit-learn
- TensorFlow / Keras
- pandas
- nltk
- NumPy
- Matplotlib

---

## Purpose

This project demonstrates practical experience with:
- End-to-end NLP pipelines
- Baseline model establishment
- Deep learning–based sentiment classification
- Structured ML experimentation and evaluation

It is part of a broader AI/ML portfolio focused on applied natural language processing.
