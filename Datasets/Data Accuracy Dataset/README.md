# Data Accuracy Dataset

## Overview

This dataset was created to evaluate how different train-test split ratios affect the performance of a machine learning spam classifier. It contains a balanced collection of legitimate (ham) and spam emails that were manually compiled specifically for this project.

The dataset remained unchanged throughout the experiment. Only the train-test split ratio varied (0.1, 0.2, 0.3, 0.4, and 0.5), allowing the effect of dataset partitioning on model performance to be evaluated without introducing changes to the underlying data.

---

## Dataset Summary

| Property     | Value                       |
| ------------ | --------------------------- |
| File Name    | `data_accuracy_dataset.csv` |
| File Format  | CSV                         |
| Total Emails | 60                          |
| Ham Emails   | 30                          |
| Spam Emails  | 30                          |

---

## Dataset Source

This dataset was manually created by the project author.

The ham emails were compiled from genuine inbox messages together with realistic examples based on everyday academic, professional, and personal communication. Spam emails were identified by reviewing messages that Gmail filtered into the spam folder, together with additional realistic spam examples collected from close friends.

No publicly available datasets were used in creating this dataset.

---

## Dataset Structure

Each record contains two fields:

| Column  | Description                           |
| ------- | ------------------------------------- |
| `label` | Email category (`ham` or `spam`)      |
| `email` | Email message used for classification |

---

## Purpose

This dataset supports the **Data Accuracy Analysis** experiment, where the same dataset is evaluated using multiple train-test split ratios to measure their effect on spam classification performance.

Using a fixed dataset ensures that any changes in accuracy, precision, recall, or F1-score are attributable to the train-test split configuration rather than differences in the data itself.

---

## Notes

* Balanced dataset (30 ham and 30 spam emails).
* All emails were manually curated.
* Designed for educational and research purposes.
* Intended for binary email classification experiments using supervised machine learning algorithms.
