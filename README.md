
# Breast Cancer Diagnosis: Comparative Machine Learning Analysis

## Project Overview
This project compares four machine learning algorithms to classify breast tumours as malignant or benign using the Wisconsin Diagnostic Breast Cancer Dataset.

The objective is to evaluate model performance and identify the best-performing algorithm.

## Dataset
- 569 patients
- 30 numerical features
- 357 benign cases
- 212 malignant cases
- No missing values

## Technologies Used
- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Algorithms Compared
1. Logistic Regression
2. Linear Regression
3. K-Nearest Neighbors (KNN)
4. Decision Tree

## Data Preprocessing
- Missing-value inspection
- Feature and target separation
- Stratified 80/20 train-test split
- StandardScaler feature scaling

## Model Evaluation
Models were evaluated using:
- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix
- 5-fold Stratified Cross-Validation

## Results

| Algorithm | Accuracy | F1-score |
|---|---:|---:|
| Logistic Regression | 98.2% | 98.6% |
| Linear Regression | 95.6% | 96.6% |
| KNN | 95.6% | 96.6% |
| Decision Tree | 93.9% | 95.1% |

Logistic Regression achieved the best overall performance on the test dataset.

## Key Learning
This project strengthened my understanding of:
- Classification algorithms
- Data preprocessing
- Feature scaling
- Model evaluation
- Confusion matrix interpretation
- Machine learning limitations

## Project Files
- `breast_cancer_ml.ipynb` — Python implementation
- `breast_cancer_ml_report.pdf` — Detailed project report

## Disclaimer
This is an educational machine learning project. It is not a clinically validated medical diagnostic system.

## Author
Muhammad Ayan

