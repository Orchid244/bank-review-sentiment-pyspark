# Model Evaluation Results

This file summarizes the model evaluation results from the PySpark sentiment classification experiments.

All models were evaluated using the same label column and the same train/test split to ensure fair comparison.

## Model Comparison

| Model | Feature Method | F1 Score | Accuracy | Weighted Precision | Weighted Recall | AUC |
|---|---|---:|---:|---:|---:|---:|
| LogisticRegression | TF-IDF unigram | 0.9141 | 0.9176 | 0.9125 | 0.9176 | 0.8736 |
| LinearSVC | TF-IDF unigram | 0.9108 | 0.9176 | 0.9108 | 0.9176 | 0.8805 |
| NaiveBayes | TF-IDF unigram | 0.9202 | 0.9206 | 0.9198 | 0.9206 | 0.7591 |

## Key Finding

The NaiveBayes model achieved the highest F1 score and accuracy among the tested models:

- F1 Score: 0.9202
- Accuracy: 0.9206
- Weighted Precision: 0.9198
- Weighted Recall: 0.9206

Although LinearSVC achieved a higher AUC score, NaiveBayes was selected for further tuning because it delivered the best F1 score, which is more suitable for evaluating balanced classification performance in this sentiment classification task.