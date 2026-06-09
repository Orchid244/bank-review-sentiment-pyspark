# Bank Review Sentiment Analytics with PySpark

This project builds a PySpark-based machine learning workflow for bank customer review sentiment classification. It covers environment setup, data loading, data cleaning, exploratory data analysis, text feature engineering, model training, model comparison, and final model selection.

The project was developed as a big data analytics project using Spark ML to process customer review text and classify review sentiment.

---

## Project Overview

Customer reviews contain valuable information about user satisfaction, service quality, and customer experience. This project analyzes bank review data and builds sentiment classification models to identify the sentiment of customer feedback.

The workflow includes:

1. Environment setup and audit
2. Data loading with PySpark
3. Data cleaning and sentiment label standardization
4. Exploratory data analysis
5. Text feature extraction using TF-IDF unigram features
6. Model training with Spark ML
7. Model comparison and evaluation
8. Final model selection

---

## Tech Stack

- Python
- PySpark
- Spark ML
- Spark NLP
- Pandas
- Matplotlib
- WordCloud
- TF-IDF
- Logistic Regression
- LinearSVC
- Naive Bayes

---

## Dataset

The original dataset contains **1,927 bank customer review records**.

Main columns include:

| Column | Description |
|---|---|
| author | Review author |
| date | Review date |
| location | Review or user location |
| bank | Bank name |
| star | Rating score |
| text | Review text |
| like | Number of likes |
| sentiment | Sentiment label |

For privacy and data usage reasons, the full original dataset is not included in this repository. A small anonymized sample dataset may be provided under the `data_sample/` folder for demonstration purposes.

---

## Repository Structure

```text
bank-review-sentiment-pyspark/
├── README.md
├── requirements.txt
├── .gitignore
├── notebooks/
│   └── bank_review_sentiment_analysis.ipynb
├── data_sample/
│   └── bank_reviews_sample.csv
├── results/
│   ├── model_metrics.csv
│   ├── model_metrics.md
│   ├── final_model_summary.md
│   └── data_summary.md

```

---

## Methodology

### 1. Data Loading and Cleaning

The dataset was loaded using PySpark. The review text and sentiment labels were checked and cleaned before model training.

Main cleaning steps include:

- Loading the raw review data with Spark
- Checking dataset size and schema
- Handling missing or invalid values
- Cleaning text fields
- Standardizing sentiment labels
- Preparing the data for machine learning

### 2. Feature Engineering

Text features were generated using TF-IDF unigram features. This approach converts review text into numerical feature vectors that can be used by Spark ML classification models.

### 3. Model Training

Several machine learning models were trained and compared:

- Logistic Regression
- LinearSVC
- Naive Bayes

### 4. Model Evaluation

Models were evaluated using multiple classification metrics:

- F1 Score
- Accuracy
- Weighted Precision
- Weighted Recall
- AUC

---

## Model Results

| Model | F1 Score | Accuracy | Weighted Precision | Weighted Recall | AUC |
|---|---:|---:|---:|---:|---:|
| Logistic Regression | 0.9141 | 0.9176 | 0.9125 | 0.9176 | 0.8736 |
| LinearSVC | 0.9108 | 0.9176 | 0.9108 | 0.9176 | 0.8805 |
| Naive Bayes | 0.9202 | 0.9206 | 0.9198 | 0.9206 | 0.7591 |

Naive Bayes achieved the highest F1 score and accuracy among the tested models.

```text
Best F1 Score: 0.9202
Best Accuracy: 0.9206
```

Although LinearSVC achieved a higher AUC score, Naive Bayes was selected for further tuning because it achieved the best F1 score, which was used as the main metric for model selection.

Detailed results are available in the `results/` folder.

---

## Key Findings

- Built a PySpark-based sentiment classification workflow for bank customer reviews.
- Processed 1,927 review records for machine learning analysis.
- Applied TF-IDF unigram feature engineering for text classification.
- Compared Logistic Regression, LinearSVC, and Naive Bayes models using Spark ML.
- Achieved approximately **92.1% accuracy** and **92.0% F1 score** with the Naive Bayes model.

---

## How to Run

### 1. Clone the repository

```bash
git clone https://github.com/your-username/bank-review-sentiment-pyspark.git
cd bank-review-sentiment-pyspark
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Open the notebook

```bash
jupyter notebooks notebooks/bank_review_sentiment_analysis.ipynb
```

---

## Requirements

Main dependencies include:

```text
pandas
numpy
matplotlib
wordcloud
pyspark
spark-nlp
pyarrow
jupyter
```

The experiment environment used:

```text
Python 3.12.13
Java 17.0.18
PySpark 3.1.2
Spark NLP 3.4.4
```

---

## Notes

- The full original dataset is not included due to privacy and data usage considerations.
- The notebook contains the main implementation and experiment workflow.
- The `results/` folder contains model evaluation summaries and project result documentation.
- The project is intended for portfolio and academic demonstration purposes.

---

## Project Status

Completed as a big data analytics and machine learning project.