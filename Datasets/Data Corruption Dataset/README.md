# Data Corruption Dataset

## Overview

This dataset was created to investigate how corrupted data affects the performance of a machine learning spam classifier. It contains a balanced collection of spam and legitimate (ham) emails that were manually compiled specifically for this project.

Unlike the Data Accuracy Analysis, which evaluates different train-test split ratios using a fixed dataset, this dataset was used to examine how introducing incorrect labels into the training data influences model performance.

---

## Dataset Summary

| Property     | Value                         |
| ------------ | ----------------------------- |
| File Name    | `data_corruption_dataset.csv` |
| File Format  | CSV                           |
| Total Emails | 40                            |
| Ham Emails   | 20                            |
| Spam Emails  | 20                            |

---

## Dataset Source

This dataset was manually created by the project author.

Spam emails were collected by reviewing messages filtered into the Gmail spam folder, while legitimate emails were compiled from genuine inbox messages together with realistic examples based on everyday communication. Additional email samples were also inspired by messages shared by close friends.

No publicly available datasets were used in the creation of this dataset.

---

## Dataset Structure

Each record consists of two fields:

| Column  | Description                                |
| ------- | ------------------------------------------ |
| `label` | Email classification (`spam` or `ham`)     |
| `email` | Email content used for spam classification |

---

## Purpose

The dataset supports the **Data Corruption Analysis** experiment by demonstrating how machine learning models respond when the quality of training data is reduced through label corruption.

The experiment evaluates how increasing levels of corrupted labels affect classification accuracy, precision, recall, and F1-score, highlighting the importance of maintaining high-quality training data in supervised machine learning.

---

## Notes

* Balanced dataset containing 20 ham and 20 spam emails.
* All email samples were manually curated.
* Designed for educational and experimental purposes.
* Used to demonstrate the impact of data quality on spam classification performance.
