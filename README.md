# Fake News Detection Using Natural Language Processing and Recurrent Neural Networks (RNN)

## 📌 Project Overview

The rapid growth of digital media and online news platforms has increased the spread of fake and misleading information. Identifying fake news manually is time-consuming and challenging due to the large volume of information shared every day.

This project aims to develop an automated **Fake News Detection System** using Natural Language Processing (NLP) and Deep Learning.

A Simple Recurrent Neural Network (RNN) is developed to analyze news article text and classify it into two categories:

- **Fake News (0)**
- **Real News (1)**

The model learns textual patterns from news articles and predicts whether the given news content is fake or real.

## 🎯 Project Objectives

- Collect and combine fake and real news datasets.
- Perform text cleaning and preprocessing using NLP techniques.
- Convert textual data into numerical sequences using tokenization.
- Apply padding to maintain uniform input sequence lengths.
- Develop a Simple RNN-based deep learning model.
- Train and evaluate the model using training and testing datasets.
- Predict whether news articles belong to fake or real categories.

## 📂 Project Structure

```text
Fake-News-Detection-RNN/
│
├── fake.csv
├── true.csv
├── RNN_Model.ipynb
├── README.md
└── requirements.txt
```

## 📊 Dataset Description

The project uses two datasets:

**1. Fake News Dataset (`fake.csv`)**
- Contains news articles identified as fake news.
- The target label is assigned as 0.

**2. Real News Dataset (`true.csv`)**
- Contains news articles identified as real news.
- The target label is assigned as 1.

Both datasets are combined into a single dataset using Pandas.

The project uses the `text` column for classification.

## 🛠️ Technologies and Libraries Used

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Development Environment | Jupyter Notebook |
| Data Manipulation | Pandas, NumPy |
| Data Visualization | Matplotlib, Seaborn |
| Natural Language Processing | NLTK, Regular Expressions |
| Text Processing | Keras Tokenizer |
| Deep Learning | TensorFlow, Keras |
| Machine Learning Utilities | Scikit-learn |

## ⚙️ Project Workflow

### 1. Data Collection and Exploration

- Load fake and real news datasets.
- Explore dataset dimensions and records.
- Select the required text column.
- Assign binary classification labels.
- Combine both datasets.

### 2. Text Preprocessing Using NLP

The following preprocessing techniques are applied:

- HTML tag removal.
- URL removal.
- Lowercase conversion.
- Contraction expansion.
- English stopword removal.

### 3. Tokenization and Text Representation

- Create a Keras Tokenizer.
- Set vocabulary size to 10,000.
- Define an Out-of-Vocabulary (OOV) token.
- Generate word-to-integer mappings.
- Convert news text into numerical sequences.

### 4. Sequence Padding

To maintain a uniform input length:

- Maximum sequence length: 300.
- Padding type: Post.
- Truncating type: Post.

### 5. Train-Test Split

The processed dataset is divided into:

- 80% Training Data.
- 20% Testing Data.

The `train_test_split()` function from Scikit-learn is used with `random_state=2`.

### 6. RNN Model Development

A Sequential Deep Learning model is developed using the following layers:

| Layer | Configuration |
|---|---|
| Embedding | Input dimension: 10,000 |
| Embedding Output | 64 dimensions |
| SimpleRNN | 64 units |
| RNN Activation | Tanh |
| Dense | 1 neuron |
| Output Activation | Sigmoid |

### 7. Model Compilation and Training

The model is compiled using:

- Optimizer: Adam
- Loss Function: Binary Crossentropy
- Evaluation Metric: Accuracy
- Number of Epochs: 10

The model is trained using the training dataset.

### 8. Model Evaluation

The trained model is evaluated using the testing dataset.

The evaluation provides:
- Test Loss.
- Test Accuracy.

### 9. Prediction

The model performs predictions on individual samples from:

- Training Dataset.
- Testing Dataset.

The predicted probability is converted into a binary classification using rounding.

## 🧠 RNN Model Architecture

```text
       Input News Text
              |
              v
       Tokenization
              |
              v
       Sequence Padding
              |
              v
       Embedding Layer
         (64 Dimensions)
              |
              v
       SimpleRNN Layer
          (64 Units)
              |
              v
        Dense Layer
          (1 Neuron)
              |
              v
     Sigmoid Activation
              |
              v
      Classification
          /      \
         /        \
        v          v
    Fake News   Real News
       (0)         (1)
```

## 📈 Model Configuration

| Parameter | Value |
|---|---|
| Vocabulary Size | 10,000 |
| Embedding Dimension | 64 |
| Maximum Sequence Length | 300 |
| RNN Units | 64 |
| Activation Function | Tanh |
| Output Activation | Sigmoid |
| Optimizer | Adam |
| Loss Function | Binary Crossentropy |
| Epochs | 10 |
| Training Data | 80% |
| Testing Data | 20% |

## 💻 Installation and Execution

### Step 1: Clone the Repository

```bash
git clone <your-github-repository-url>
```

### Step 2: Navigate to the Project Folder

```bash
cd Fake-News-Detection-RNN
```

### Step 3: Install Required Libraries

```bash
pip install -r requirements.txt
```

### Step 4: Download NLTK Stopwords

```python
import nltk
nltk.download('stopwords')
```

### Step 5: Run the Jupyter Notebook

```bash
jupyter notebook
```

Open `RNN_Model.ipynb` and execute the cells sequentially.

**Note:** Keep `fake.csv` and `true.csv` in the project directory before executing the notebook.

## 📋 Expected Output

The trained RNN model produces a probability for each input news article.

The probability is converted into a binary prediction:

- 0 → Fake News
- 1 → Real News

The notebook demonstrates predictions using individual training and testing samples.

## 🚀 Future Enhancements

- Implement LSTM and GRU architectures for performance comparison.
- Explore Bidirectional LSTM for contextual text learning.
- Add a confusion matrix and classification report.
- Evaluate using precision, recall, and F1-score.
- Develop a web application for user-friendly news classification.
- Explore transformer-based models such as BERT.

## 🎓 Conclusion

This project demonstrates how Natural Language Processing and Deep Learning can be combined to automate fake news detection.

By applying text preprocessing, tokenization, sequence padding, and a Simple Recurrent Neural Network, the system learns patterns from news articles and classifies them as fake or real.

The project provides practical experience in NLP, text representation, deep learning model development, model training, evaluation, and prediction.

## 👩‍💻 Author

**Saisowmya Neela**

Aspiring Data Analyst | Data Science and AI Enthusiast

**Skills:** Python | SQL | Machine Learning | Deep Learning | NLP | Generative AI

---

*If you find this project useful, consider giving the repository a ⭐ on GitHub.*
