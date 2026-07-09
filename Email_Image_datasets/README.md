# Email Image Datasets

## Overview

This directory contains screenshot images of the emails used throughout the Spam Classifier Analysis Project 2026.

Unlike the CSV datasets, which contain the extracted text and labels used for machine learning experiments, these images preserve the original visual appearance of the emails. They provide a reference to how spam and legitimate (ham) emails appear in real-world inboxes.

---

## Purpose

The image datasets were included to:

- Preserve examples of the original email content.
- Demonstrate the visual differences between spam and legitimate emails.
- Support documentation of the dataset creation process.
- Provide reference material for future Optical Character Recognition (OCR), image-based spam detection, or multimodal AI experiments.

---

## Dataset Structure

```
Email_Image_datasets/
├── Ham mails/
│   ├── ham_1.jpg
│   ├── ...
│   └── ham_10.jpg
│
├── Spam mails/
│   ├── spam_1.jpg
│   ├── ...
│   └── spam_10.jpg
│
└── README.md
```

---

## Dataset Summary

| Category | Number of Images |
|-----------|-----------------:|
| Ham Emails | 10 |
| Spam Emails | 10 |
| **Total** | **20** |

---

## Source of Images

The screenshots were collected by the project author during dataset creation.

The images consist of:

- genuine spam emails received in personal email accounts,
- legitimate emails from personal inboxes,
- emails collected with permission from close friends.

No public image datasets were used.

---

## Relationship to the CSV Datasets

These screenshots are intended for documentation and visual reference only.

The machine learning models contained in this repository were trained using the CSV datasets located in:

```
Datasets/
├── Data Accuracy Dataset/
└── Data Corruption Dataset/
```

Only the text extracted into those CSV files was used for training and evaluation.

---

## Possible Future Applications

Although not used directly in this project, these image datasets could support future work involving:

- OCR (Optical Character Recognition)
- Vision-language models
- Image-based spam detection
- Multimodal AI systems
- Email interface analysis 