# Sequence Models for NLP

This directory contains implementations of sequence-based neural network models used for natural language processing tasks. These models are designed to capture word order, temporal dependencies, and contextual meaning in text data.

The notebooks in this folder build upon earlier preprocessing and feature engineering steps, using tokenized and padded sequences as input.

---

## Models Included

### 1. Long Short-Term Memory (LSTM)
**File:** `01_lstm_model.ipynb`

- Uses LSTM layers to model long-range dependencies in text
- Effective for sentiment analysis and sequential classification tasks
- Demonstrates:
  - Embedding layers
  - Sequence padding
  - Binary or multi-class classification

**Key Concepts:**
- Vanishing gradient mitigation
- Memory cells and gates
- Context-aware sequence learning

---

### 2. Gated Recurrent Unit (GRU)
**File:** `02_gru_model.ipynb`

- A lighter alternative to LSTM with fewer parameters
- Faster training while maintaining strong performance
- Demonstrates:
  - Gated sequence modeling
  - Efficient recurrent architectures

**Key Concepts:**
- Update and reset gates
- Reduced computational complexity
- Practical tradeoffs vs LSTM

### 3. Character-Level GRU (Char-RNN)
**File:** `03_gru_char_rnn.ipynb`

- Implements a GRU-based recurrent neural network trained at the character level
- Learns sequential character patterns rather than word tokens
- Demonstrates generative and predictive text modeling

**Key Concepts:**
- Character embeddings
- Sequential dependency learning
- Language modeling fundamentals
- Tradeoffs between character-level and word-level representations

---

## Input Features

Both models operate on:
- Tokenized text sequences
- Padded inputs to ensure uniform length
- Integer-encoded vocabulary representations


---

## Training & Evaluation

Each notebook includes:
- Model definition and compilation
- Training with validation data
- Performance evaluation using accuracy and loss metrics
- Visualization of training curves (when applicable)

---

## Technologies Used

- Python
- TensorFlow / Keras
- NumPy
- Matplotlib
- Jupyter Notebook

---

## Purpose

These sequence models demonstrate practical experience with:
- Deep learning for NLP
- Recurrent neural networks
- End-to-end text classification pipelines

They serve as part of a broader AI/ML portfolio showcasing applied natural language processing techniques.
