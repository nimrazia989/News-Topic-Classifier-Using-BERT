# News Topic Classifier Using BERT

## Overview

This project fine-tunes the **BERT (bert-base-uncased)** model for multi-class news topic classification using the **AG News Dataset**. The model classifies news headlines into one of four categories:

* 🌍 World
* ⚽ Sports
* 💼 Business
* 🔬 Sci/Tech

To ensure compatibility with systems that do not have a GPU, a subset of the dataset is used:

* **Training Samples:** 2,000
* **Test Samples:** 500

For higher accuracy, the full AG News dataset can be used on Google Colab or another GPU-enabled environment.

---

## Features

* Fine-tunes a pretrained BERT model
* Uses Hugging Face Transformers and Datasets
* Multi-class text classification
* Performance evaluation with Accuracy, Precision, Recall, and F1-Score
* Supports prediction on custom news headlines

---

## Dataset

The project uses the AG News dataset, which contains news articles categorized into four classes.

| Label | Category |
| ----- | -------- |
| 0     | World    |
| 1     | Sports   |
| 2     | Business |
| 3     | Sci/Tech |

Example headlines:

| Headline                     | Category |
| ---------------------------- | -------- |
| UN discusses climate policy  | World    |
| Manchester wins championship | Sports   |
| Stock market rises sharply   | Business |
| New AI model released        | Sci/Tech |

---

## Technologies Used

* Python
* PyTorch
* Hugging Face Transformers
* Hugging Face Datasets
* Scikit-learn
* NumPy

---

## Installation

Clone the repository:

```bash
git clone https://github.com/your-username/news-topic-classifier-bert.git
cd news-topic-classifier-bert
```

Install dependencies:

```bash
pip install transformers datasets torch scikit-learn pandas numpy
```

---

## Project Structure

```text
News-Topic-Classifier-BERT/
│
├── train.py
├── README.md
├── requirements.txt
├── results/
├── logs/
└── saved_model/
```

---

## Model Architecture

The project uses:

* Pretrained Model: bert-base-uncased
* Maximum Sequence Length: 128
* Number of Classes: 4
* Optimizer: AdamW
* Learning Rate: 2e-5
* Epochs: 2
* Batch Size: 8

---

## Training

Run the training script:

```bash
python train.py
```

The script will:

1. Load the AG News dataset
2. Select 2,000 training samples and 500 test samples
3. Tokenize text using BERT tokenizer
4. Fine-tune BERT for classification
5. Evaluate performance on the test set

---

## Evaluation Metrics

The model is evaluated using:

* Accuracy
* Precision
* Recall
* F1-Score

Expected performance:

### CPU-Friendly Subset

| Metric   | Score     |
| -------- | --------- |
| Accuracy | 88% - 93% |
| F1 Score | 88% - 93% |

### Full Dataset (GPU)

| Metric   | Score     |
| -------- | --------- |
| Accuracy | 94% - 96% |
| F1 Score | 94% - 96% |

---

## Making Predictions

Example:

```python
predict_news("Apple launches new AI-powered iPhone")
```

Output:

```text
Sci/Tech
```

Another example:

```python
predict_news("Pakistan wins cricket series")
```

Output:

```text
Sports
```

---

## Results

The fine-tuned BERT model successfully learns contextual information from news headlines and achieves strong classification performance across all four categories. Even when trained on a reduced dataset for CPU compatibility, the model demonstrates high accuracy and generalization capability.

---

## Future Improvements

* Train on the full AG News dataset
* Deploy using Streamlit or Flask
* Hyperparameter tuning
* Experiment with RoBERTa and DistilBERT
* Add model explainability using SHAP or LIME

---

## Learning Outcomes

Through this project, you will learn:

* Natural Language Processing (NLP)
* Transfer Learning with BERT
* Text Tokenization
* Fine-Tuning Transformer Models
* Model Evaluation
* Multi-Class Text Classification

---

## Author

**Nimra Zia**

BS Artificial Intelligence

Machine Learning & Natural Language Processing Enthusiast
