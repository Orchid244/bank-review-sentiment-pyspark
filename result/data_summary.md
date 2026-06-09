# Data Summary

This project uses a bank customer review dataset for sentiment classification.

## Dataset Information

| Item | Description |
|---|---|
| Dataset size | 1,927 review records |
| Task | Bank review sentiment classification |
| Framework | PySpark |
| Target column | sentiment |

## Main Columns

The dataset contains the following main columns:

| Column | Description |
|---|---|
| author | Review author |
| date | Review date |
| location | User or review location |
| bank | Bank name |
| star | Rating score |
| text | Review text |
| like | Number of likes |
| sentiment | Sentiment label |

## Data Processing

The original dataset was cleaned before model training. The main processing steps include:

1. Loading the raw review data with Spark
2. Checking missing or invalid values
3. Cleaning review text
4. Standardizing sentiment labels
5. Preparing the dataset for machine learning

## Data Availability

The full original dataset is not included in this GitHub repository due to privacy and data usage considerations.

Only a small anonymized sample dataset is provided for demonstration.