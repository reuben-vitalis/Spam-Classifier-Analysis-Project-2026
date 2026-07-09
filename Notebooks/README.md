# Notebooks

## Overview

This folder contains the Jupyter Notebook (`.ipynb`) files used to perform the experiments documented in this repository. The notebooks were created and executed in Google Colab using Python and scikit-learn. They provide the complete experimental workflow including dataset preparation, preprocessing, model training, prediction, performance evaluation, and accuracy visualization.

---

## Notebook List

| Notebook | Experiment | Variable |
| --- | --- | --- |
| `SPAM_CLASSIFIER_0_1.ipynb` | Data Accuracy Analysis | test_size = 0.1 |
| `SPAM_CLASSIFIER_0_2.ipynb` | Data Accuracy Analysis | test_size = 0.2 |
| `SPAM_CLASSIFIER_0_3.ipynb` | Data Accuracy Analysis | test_size = 0.3 |
| `SPAM_CLASSIFIER_0_4.ipynb` | Data Accuracy Analysis | test_size = 0.4 |
| `SPAM_CLASSIFIER_0_5.ipynb` | Data Accuracy Analysis | test_size = 0.5 |
| `Spam_classifier_on_data_corruption.ipynb` | Data Corruption Analysis | Corruption: 0%, 20%, 50% |

---

## Notebook Contents

Each notebook contains the following steps:

1. **Library imports** — scikit-learn, pandas, CountVectorizer, MultinomialNB
2. **Dataset loading** — manually curated real-world spam and ham emails
3. **Train-test split** — splitting data based on the experiment variable
4. **Feature extraction** — converting email text to numerical vectors using CountVectorizer
5. **Model training** — fitting a Multinomial Naive Bayes classifier
6. **Prediction and evaluation** — accuracy score, precision, recall, F1-score
7. **Live verification** — testing the model on unseen emails
8. **Accuracy visualization** — Matplotlib bar chart summarizing results

---

## Experiment Results

### Data Accuracy Analysis

| Notebook | test_size | Training | Testing | Accuracy |
| --- | --- | --- | --- | --- |
| SPAM_CLASSIFIER_0_1 | 0.1 | 54 | 6 | 66.67% |
| SPAM_CLASSIFIER_0_2 | 0.2 | 48 | 12 | 91.67% |
| SPAM_CLASSIFIER_0_3 | 0.3 | 42 | 18 | 88.89% |
| SPAM_CLASSIFIER_0_4 | 0.4 | 36 | 24 | 83.33% |
| SPAM_CLASSIFIER_0_5 | 0.5 | 30 | 30 | 86.67% |

**Best result:** test_size = 0.2 → **91.67% accuracy**

### Data Corruption Analysis

| Session | Corruption | Accuracy |
| --- | --- | --- |
| Session 1 | 0% (clean) | 100.00% |
| Session 2 | 20% | 75.00% |
| Session 3 | 50% | 50.00% |

---

## Technologies Used

- Python 3.12
- Google Colab
- pandas
- scikit-learn 1.6.1
- Matplotlib
- CountVectorizer
- Multinomial Naive Bayes

---

## Purpose

The notebooks serve as the complete experimental record for this project and support all findings documented throughout the repository. They can be re-run independently in Google Colab to reproduce all results.