# Data Accuracy Analysis

## Overview

This directory contains the implementation and results of the **Data Accuracy Analysis** performed for the Spam Classifier Analysis Project.

The objective of this experiment was to investigate how different train-test split ratios influence the performance of a machine learning spam classifier while keeping the dataset unchanged.

The same dataset containing **60 labelled emails (30 HAM and 30 SPAM)** was used throughout all experiments. Only the proportion of training and testing data was modified to observe its effect on prediction accuracy.

---

## What is Data Accuracy?

In this project, **data accuracy** refers to the correctness, relevance, and quality of the email messages used to train and evaluate the spam classifier. Accurate data should correctly represent either legitimate (HAM) or unwanted (SPAM) emails without being incorrectly labelled or containing misleading information.

A machine learning model learns patterns directly from the data it is provided. When the dataset is accurate and properly labelled, the model is more likely to learn meaningful characteristics that distinguish spam emails from legitimate emails. Poorly labelled or inaccurate data can reduce the model's ability to make reliable predictions.

To investigate this, the same high-quality dataset was used throughout all experiments while only varying the train-test split ratios. This allowed the experiment to isolate the effect of dataset distribution on model performance without introducing changes to the underlying data.

---

## Objective

This experiment was designed to investigate how different train-test split ratios influence the performance of a machine learning spam classifier while using the same dataset throughout all experiments.

In addition to evaluating the effect of dataset distribution on model accuracy, the experiment also sought to identify the **optimal train-test split ratio** for building the most reliable spam classification model from the available dataset.

The experiment aimed to answer the following questions:

* How does changing the train-test split ratio affect the accuracy of a spam classifier?
* Which train-test split provides the best balance between model learning and evaluation?
* Which configuration produces the highest-performing spam classification model?

To answer these questions, five experiments were conducted using different train-test split ratios while maintaining:

* The same dataset
* The same machine learning algorithm
* The same feature extraction method
* The same random state (42)

Keeping these variables constant ensured that dataset distribution was the only factor influencing the experimental results, allowing a fair comparison between the five models.

The experiment ultimately identified the **0.2 test size (80% training and 20% testing)** as the best-performing configuration, achieving the highest classification accuracy of **91.67%**. This configuration was therefore selected as the most suitable train-test split for developing the final spam classifier model in this project.

---

## Dataset Description

The dataset used in this experiment consists of **60 manually collected email messages**, evenly divided into:

* 30 HAM (legitimate) emails
* 30 SPAM emails

Unlike many spam classification projects that rely on publicly available datasets, every email in this dataset was collected and labelled manually.

The dataset was manually created by collecting legitimate emails from personal inbox communications and close contacts, together with spam emails identified in a Gmail spam folder and additional examples designed to reflect common phishing, scam, and unsolicited marketing messages.

The HAM emails include examples such as university communications, bootcamp notifications, GitHub activity, payment confirmations, internship updates and emails exchanged with friends. The SPAM emails include examples of phishing attempts, fake prize notifications, financial scams, suspicious promotional offers and fraudulent account verification requests.

The same dataset was intentionally used throughout all five experiments so that only the train-test split ratio changed. This ensured that any differences in model performance resulted from dataset distribution rather than changes in the underlying data.

---

## Experimental Configuration

The following configuration remained constant throughout all experiments.

| Parameter                  | Value                                       |
| -------------------------- | ------------------------------------------- |
| Dataset Size               | 60 Emails                                   |
| HAM Emails                 | 30                                          |
| SPAM Emails                | 30                                          |
| Feature Extraction         | CountVectorizer()                           |
| Machine Learning Algorithm | Multinomial Naive Bayes                     |
| Random State               | 42                                          |
| Train-Test Split           | Variable (0.1–0.5)                          |
| Evaluation Metrics         | Accuracy Score, Precision, Recall, F1-Score |

---

## Experimental Workflow

Each notebook followed the same workflow:

1. Import the required Python libraries.
2. Load the manually created dataset.
3. Split the dataset using the selected train-test ratio.
4. Convert email text into numerical features using CountVectorizer().
5. Train a Multinomial Naive Bayes classifier.
6. Predict labels for unseen emails.
7. Evaluate the classifier using:

   * Accuracy Score
   * Precision
   * Recall
   * F1-Score
8. Compare model performance across all five experiments.
9. Select the best-performing configuration for the final spam classifier model.

---

## Experiment Summary

| Test Size | Training Samples | Testing Samples |   Accuracy |
| --------: | ---------------: | --------------: | ---------: |
|       0.1 |               54 |               6 |     66.67% |
|   **0.2** |           **48** |          **12** | **91.67%** |
|       0.3 |               42 |              18 |     88.89% |
|       0.4 |               36 |              24 |     83.33% |
|       0.5 |               30 |              30 |     86.67% |

The highest classification accuracy was achieved when using a **0.2 test size**, where 80% of the dataset was allocated for training and 20% for testing.

---

## Observations from the Experiment

The spam classifier was evaluated using five different train-test split ratios ranging from **0.1** to **0.5**.

The following observations were made:

* A **0.1** test size produced an accuracy of **66.67%**.
* A **0.2** test size produced the highest accuracy of **91.67%**.
* A **0.3** test size achieved **88.89%** accuracy.
* A **0.4** test size achieved **83.33%** accuracy.
* A **0.5** test size achieved **86.67%** accuracy.

The results demonstrate that increasing or decreasing the amount of training data directly affected the classifier's predictive performance.

---

## Key Findings

The experiment produced several important findings:

* Dataset distribution has a measurable impact on machine learning performance.
* Providing the classifier with more training data generally improved its ability to recognize spam patterns.
* Very small testing datasets may not provide a reliable estimate of real-world performance.
* Larger testing datasets reduce the amount of data available for learning, which can lower prediction accuracy.
* Maintaining the same dataset while changing only the train-test split enabled a fair comparison between all experiments.
* The **80% training / 20% testing** configuration provided the best balance between model learning and evaluation and was therefore selected as the preferred configuration for the final spam classifier.

---

## Technologies Used

* Python
* Pandas
* Scikit-learn
* CountVectorizer
* Multinomial Naive Bayes
* Google Colab

---

## Project Files

```text
Data Accuracy Analysis/
│
├── README.md
├── SPAM_CLASSIFIER_0_1.ipynb
├── SPAM_CLASSIFIER_0_2.ipynb
├── SPAM_CLASSIFIER_0_3.ipynb
├── SPAM_CLASSIFIER_0_4.ipynb
└── SPAM_CLASSIFIER_0_5.ipynb
```

---

## Conclusion

This experiment demonstrated that the effectiveness of a spam classifier depends not only on the machine learning algorithm but also on how the available data is prepared and distributed.

Although the same dataset was used throughout the five experiments, varying the train-test split ratio resulted in noticeable differences in classification performance. The **0.2 test size** produced the highest accuracy of **91.67%**, indicating that this configuration provided the most effective balance between model training and evaluation.

The findings show that careful dataset preparation and an appropriate train-test split are essential for developing reliable machine learning models. Based on these results, the **80% training / 20% testing** configuration was selected as the foundation for building the final spam classifier model in this project.

---

## Author

**Reuben Vitalis**

Spam Classifier Analysis Project (2026)
