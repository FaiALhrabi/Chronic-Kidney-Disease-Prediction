# Chronic Kidney Disease Prediction Using Machine Learning

## Project Overview

This project investigates the prediction of Chronic Kidney Disease (CKD) using clinical data and supervised machine learning. It compares three classification models to identify clinical patterns associated with CKD and evaluate their predictive performance.

## Academic Information

- **Author:** Fai Mohammed
- **University:** King Fahd University of Petroleum and Minerals (KFUPM)
- **Course:** ISE 291 – Introduction to Data Science
- **Term:** 261
- **Year:** 2026
- **Project Type:** Individual Project

## Dataset

The dataset was obtained from the UCI Machine Learning Repository.

- Original observations: 400
- Original input variables: 24
- Cleaned observations: 397
- Final input features: 25
- Target: CKD or non-CKD

[Original Dataset](https://archive.ics.uci.edu/dataset/336/chronic+kidney+disease)

## Methodology

1. Data discovery and quality assessment
2. Missing value treatment
3. Outlier detection and treatment
4. Data cleaning and inconsistency correction
5. Feature encoding, scaling, and engineering
6. Exploratory data analysis (EDA)
7. Machine learning model development
8. Performance evaluation and comparison

## Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Scikit-learn

## Machine Learning Models

Three classification models were developed using a 70% training and 30% testing split:

- Decision Tree
- Random Forest
- Gaussian Naive Bayes

## Results

| Model | Accuracy | Sensitivity | Specificity | Balanced Accuracy |
|---|---:|---:|---:|---:|
| Decision Tree | 96.67% | 94.29% | 100% | 97.14% |
| Random Forest | 100% | 100% | 100% | 100% |
| Naive Bayes | 99.17% | 98.57% | 100% | 99.29% |

Random Forest achieved the highest performance, correctly classifying all 120 observations in the test set.

## Key Findings

- CKD patients generally exhibited lower hemoglobin levels.
- Serum creatinine levels were generally higher among CKD patients.
- Combining clinical measurements provided useful separation between the two classes.
- Random Forest achieved the best performance among the evaluated models.

## Repository Structure

| File | Description |
|---|---|
| FM_Project_GitHub_Public.ipynb | Complete analysis and machine learning implementation |
| chronic_kidney_disease.arff | Original dataset |
| chronic_kidney_disease.csv | Dataset in CSV format |
| README.md | Project documentation |

## How to Run

1. Download or clone this repository.
2. Install Python and the required libraries.
3. Keep the notebook and dataset files in the same directory.
4. Open the notebook using Jupyter Notebook.
5. Run all cells in sequential order.

## Limitations and Future Work

- Limited dataset size and patient population.
- Evaluation based on a single train/test split.
- Further cross-validation and external validation are recommended.
- Alternative preprocessing and model optimization methods could be investigated.

## Disclaimer

This project was developed for academic and educational purposes. The reported results do not establish clinical reliability, and the models are not intended to replace professional medical diagnosis.
