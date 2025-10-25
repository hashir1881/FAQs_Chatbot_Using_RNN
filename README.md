# FAQs Chatbot using RNN

**An intelligent FAQ answering system powered by Recurrent Neural Networks**

---

## 📑 Table of Contents

- [Overview](#-overview)
- [Problem Statement](#-problem-statement)
- [Dataset](#-dataset)
- [Tools and Technologies](#-tools-and-technologies)
- [Methods](#-methods)
- [Key Insights](#-key-insights)
- [Dashboard/Model/Output](#-dashboardmodeloutput)
- [How to Run This Project](#-how-to-run-this-project)
- [Results and Conclusion](#-results-and-conclusion)
- [Future Work](#-future-work)
- [Author and Contact](#-author-and-contact)
- [License](#-license)
- [Acknowledgments](#-acknowledgments)

---

## 📋 Overview

This project implements a Question-Answering (QA) chatbot using Recurrent Neural Networks (RNN) to automatically respond to frequently asked questions. The model is trained to understand user queries and generate appropriate single-word responses by learning patterns from a custom FAQ dataset. The system uses word embeddings and sequential processing to map questions to their corresponding answers.

---

## 🎯 Problem Statement

Organizations and websites often receive repetitive questions that consume significant time and resources to answer manually. This project addresses the challenge of automating FAQ responses by building an intelligent chatbot that can:
- Understand natural language questions
- Learn from existing FAQ pairs
- Provide accurate answers to common queries
- Handle variations in question phrasing

---

## 📊 Dataset

**Source:** Custom FAQ Dataset (`FAQs_Dataset.csv`)

The dataset contains:
- **Columns:** `question` and `answer`
- **Format:** CSV file with question-answer pairs
- **Preprocessing:** Questions and answers are tokenized, lowercased, and cleaned (removing punctuation like `?` and `'`)

**Sample Structure:**
```
question,answer
What is your name?,assistant
How many continents are there on Earth?,seven
```

---

## 🛠️ Tools and Technologies

| Category | Tools |
|----------|-------|
| **Programming Language** | Python 3.x |
| **Deep Learning Framework** | PyTorch |
| **Data Manipulation** | Pandas, NumPy |
| **Neural Network Components** | nn.Embedding, nn.RNN, nn.Linear |
| **Optimization** | Adam Optimizer |
| **Loss Function** | CrossEntropyLoss |
| **Environment** | Google Colab / Jupyter Notebook |

---

## 🔬 Methods

### 1. **Data Preprocessing**
   - Text tokenization (lowercase conversion, punctuation removal)
   - Vocabulary building with unknown token (`<UNK>`) handling
   - Text-to-indices conversion for numerical representation

### 2. **Model Architecture**
   ```
   SimpleRNN Architecture:
   ├── Embedding Layer (vocab_size → 50 dimensions)
   ├── RNN Layer (50 → 64 hidden units)
   └── Fully Connected Layer (64 → vocab_size)
   ```

### 3. **Training Configuration**
   - **Batch Size:** 1
   - **Learning Rate:** 0.001
   - **Epochs:** 20
   - **Optimizer:** Adam
   - **Loss Function:** CrossEntropyLoss

### 4. **Prediction Pipeline**
   - Question tokenization and numerical conversion
   - Forward pass through the trained model
   - Softmax activation for probability distribution
   - Confidence threshold (0.5) for uncertain responses

---

## 💡 Key Insights

1. **Vocabulary Size:** The model learns from a vocabulary of 431 unique tokens extracted from the FAQ dataset
2. **Embedding Representation:** 50-dimensional word embeddings capture semantic relationships between words
3. **Sequential Learning:** RNN architecture effectively captures word order and context in questions
4. **Single-Word Answers:** The model is designed to predict one-word responses, making it suitable for concise FAQ scenarios
5. **Confidence Handling:** Threshold-based prediction prevents the model from providing unreliable answers

---

## 📈 Dashboard/Model/Output

### Model Output Example:
```python
Input: "How many continents are there on Earth?"
Output: "seven"

Input: "Unknown question outside training data"
Output: "I don't Know"
```

### Training Progress:
```
Epoch 1, Loss: XX.XXXX
Epoch 2, Loss: XX.XXXX
...
Epoch 20, Loss: XX.XXXX
```

The loss decreases over epochs, indicating successful learning of question-answer patterns.

---

## 🚀 How to Run This Project

### Prerequisites
```bash
pip install pandas numpy torch
```

### Step-by-Step Execution

1. **Clone or Download the Project**
   ```bash
   # Create a new directory for the project
   mkdir faqs_chatbot
   cd faqs_chatbot
   ```

2. **Prepare the Dataset**
   - Place `FAQs_Dataset.csv` in the project directory
   - Ensure the CSV has columns: `question ` and `answer`

3. **Run the Training Script**
   ```python
   # Load and preprocess data
   python train_chatbot.py
   ```

4. **Make Predictions**
   ```python
   # Use the trained model
   predict(model, "How many continents are there on Earth?")
   ```

### File Structure
```
faqs_chatbot/
│
├── FAQs_Dataset.csv          # Dataset file
├── train_chatbot.py          # Training script
├── model.pth                 # Saved model (after training)
└── README.md                 # This file
```

---

## 📊 Results and Conclusion

### Results:
- The RNN model successfully learns to map questions to answers from the FAQ dataset
- Training loss decreases consistently across 20 epochs, demonstrating effective learning
- The model can predict answers with a confidence threshold mechanism
- Successfully handles unknown queries by responding "I don't Know"

### Conclusion:
This project demonstrates the practical application of RNN-based sequence modeling for FAQ automation. The simple yet effective architecture proves that even basic recurrent networks can learn meaningful question-answer mappings. The implementation showcases:
- End-to-end NLP pipeline (tokenization → embedding → prediction)
- Custom dataset handling with PyTorch
- Practical confidence thresholding for production readiness

### Limitations:
- Single-word answer constraint limits response complexity
- Small vocabulary size may not generalize to diverse questions
- Simple RNN architecture may struggle with long-term dependencies

---

## 🔮 Future Work

1. **Model Enhancements:**
   - Implement LSTM/GRU for better long-term dependency handling
   - Add attention mechanism for improved context understanding
   - Experiment with bidirectional RNNs

2. **Multi-word Answers:**
   - Extend to sequence-to-sequence architecture for complete sentence generation
   - Implement beam search for better answer decoding

3. **Dataset Expansion:**
   - Collect larger, domain-specific FAQ datasets
   - Add data augmentation techniques (paraphrasing, synonym replacement)

4. **Production Features:**
   - Deploy as REST API using Flask/FastAPI
   - Add web interface for user interaction
   - Implement conversation history tracking

5. **Advanced Techniques:**
   - Fine-tune pre-trained models (BERT, GPT)
   - Add retrieval-augmented generation (RAG)
   - Implement multi-turn conversation capability

6. **Evaluation Metrics:**
   - Add accuracy, precision, recall metrics
   - Implement BLEU score for answer quality
   - User feedback mechanism for continuous improvement

---

## 👤 Author and Contact

**Author:** **Muhammad Hashim**
