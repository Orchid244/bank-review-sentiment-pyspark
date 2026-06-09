# Final Model Summary

This document summarizes the final model selection process for the bank review sentiment classification project.

## Why This Model Was Selected

Several machine learning models were compared in this project, including:

- Logistic Regression
- LinearSVC
- NaiveBayes

Among these models, **NaiveBayes achieved the best overall F1 score**.

Since the F1 score considers both precision and recall, it was used as the main metric for model selection. This is especially useful for sentiment classification tasks where balanced model performance is important.

## Model Comparison Results

| Model | F1 Score | Accuracy | Weighted Precision | Weighted Recall | AUC |
|---|---:|---:|---:|---:|---:|
| Logistic Regression | 0.9141 | 0.9176 | 0.9125 | 0.9176 | 0.8736 |
| LinearSVC | 0.9108 | 0.9176 | 0.9108 | 0.9176 | 0.8805 |
| NaiveBayes | 0.9202 | 0.9206 | 0.9198 | 0.9206 | 0.7591 |

## Key Result

NaiveBayes achieved the highest F1 score and accuracy among the compared models:

```text
F1 Score: 0.9202
Accuracy: 0.9206
```

Therefore, **NaiveBayes was selected for further tuning and used as the final model direction**.

## Note

The notebook records the final selected model and tuning parameters. The confirmed evaluation metrics above are from the model comparison output.