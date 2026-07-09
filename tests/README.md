# Tests

## Overview

This folder documents the experimental testing performed to evaluate the performance of the spam classifier.

Unlike traditional software projects that use automated unit tests, this project focuses on experimental evaluation of a machine learning model. The experiments were designed to measure how different dataset conditions affect the classifier's performance.

---

## Experiments Performed

### 1. Data Accuracy Analysis

Objective:
- Evaluate how different train-test split ratios affect the performance of the spam classifier.
- Determine the train-test split that produces the highest classification accuracy.

Five experiments were performed using the following test sizes:

| Test Size | Training Size | Accuracy |
|-----------|--------------|----------|
| 0.1 | 90% | 66.67% |
| 0.2 | 80% | 91.67% |
| 0.3 | 70% | 88.89% |
| 0.4 | 60% | 83.33% |
| 0.5 | 50% | 86.67% |

### Key Finding

The highest accuracy (91.67%) was achieved using a test size of **0.2**, indicating that an 80/20 train-test split provided the best balance between training data and evaluation data for this dataset.

---

### 2. Data Corruption Analysis

Objective:
- Evaluate how corrupted training labels affect spam classifier performance.
- Demonstrate the importance of dataset integrity in machine learning.

Three experiments were performed.

| Label Corruption | Accuracy |
|-----------------|----------|
| 0% | 100% |
| 20% | 75% |
| 50% | 50% |

### Key Finding

The classifier's performance decreased as the amount of corrupted data increased.

This demonstrates that machine learning models learn directly from the quality of their training data. Poor-quality or intentionally corrupted data significantly reduces prediction accuracy and reliability.

---

## Testing Methodology

Each experiment followed the same workflow:

1. Load the dataset.
2. Split the dataset into training and testing sets.
3. Convert email text into numerical features using CountVectorizer.
4. Train a Multinomial Naive Bayes classifier.
5. Generate predictions.
6. Measure performance using:
   - Accuracy Score
   - Precision
   - Recall
   - F1-Score

---

## Technologies Used

- Python
- Google Colab
- Pandas
- Scikit-learn
- CountVectorizer
- Multinomial Naive Bayes

---

## Conclusion

The experiments confirmed two important observations:

- Selecting an appropriate train-test split improves spam classifier performance.
- Maintaining clean and correctly labelled training data is essential for building reliable machine learning models.

The testing performed in this project demonstrates that both dataset quality and dataset integrity directly influence the effectiveness of AI-based spam detection systems.