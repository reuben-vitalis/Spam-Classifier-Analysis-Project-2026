# Spam Classifier Performance and Data Integrity Analysis

**Author:** Reuben Vitalis  
**GitHub:** [@reuben-vitalis](https://github.com/reuben-vitalis)  
**Year:** 2026  

---

## Project Overview

This project builds, evaluates, and stress-tests a machine learning spam classifier using real emails collected from personal Gmail inboxes in Kenya. The classifier is built using Python and scikit-learn's Multinomial Naive Bayes algorithm and is subjected to two independent experiments designed to answer two critical questions in machine learning and AI security:

1. **How does the train-test split ratio affect model accuracy?**
2. **How does corrupted training data degrade model performance?**

The second question connects directly to a real-world AI security threat known as **data poisoning** — a technique where an attacker deliberately corrupts the labels of training data to manipulate how a machine learning model behaves. This project demonstrates that threat empirically, using a classifier trained on real spam emails received in Kenya.

All datasets were manually curated from real Gmail spam folders and legitimate inbox messages, with additional examples contributed by peers. Several emails reference Kenyan services — M-Pesa, Safaricom, Kilimall, Jumia, PropertyPro, Equity Bank — to ground the project in a locally relevant context.

---

## Repository Structure

```
Spam-Classifier-Analysis-Project-2026/
│
├── README.md                           ← You are here
├── requirements.txt                    ← Python dependencies
├── .gitignore                          ← Files excluded from version control
├── LICENSE                             ← Project license
│
├── Datasets/
│   ├── README.md                       ← Dataset documentation
│   ├── Data Accuracy Dataset/
│   │   └── data_accuracy_dataset.csv   ← 60 emails (30 spam, 30 ham)
│   └── Data Corruption Dataset/
│       └── data_corruption_dataset.csv ← 40 emails (20 spam, 20 ham)
│
├── Notebooks/
│   ├── README.md                       ← Notebook documentation
│   ├── SPAM_CLASSIFIER_0_1.ipynb       ← test_size = 0.1 experiment
│   ├── SPAM_CLASSIFIER_0_2.ipynb       ← test_size = 0.2 experiment
│   ├── SPAM_CLASSIFIER_0_3.ipynb       ← test_size = 0.3 experiment
│   ├── SPAM_CLASSIFIER_0_4.ipynb       ← test_size = 0.4 experiment
│   ├── SPAM_CLASSIFIER_0_5.ipynb       ← test_size = 0.5 experiment
│   └── Spam_classifier_on_data_corruption.ipynb ← Corruption experiment
│
├── src/
│   ├── Data Accuracy Analysis/
│   │   └── README.md                   ← Test size experiment documentation
│   └── Data Corruption Analysis/
│       └── README.md                   ← Label corruption experiment documentation
│
├── Documentations/
│   └── README.md                       ← Extended project documentation
│
├── Image-datasets/                     ← Screenshots and visual assets
│
└── tests/
    └── README.md                       ← Verification and testing documentation
```

---

## Experiment A — Data Corruption Analysis

**Dataset:** 40 emails (20 spam, 20 ham)  
**Algorithm:** Multinomial Naive Bayes  
**scikit-learn version:** 1.6.1  
**Variable:** Percentage of training labels deliberately flipped (corrupted)

This experiment simulates a **data poisoning attack** — a real-world AI security threat where an adversary corrupts training labels to degrade model behaviour. The model is trained on increasingly corrupted data while being evaluated on a clean, unmodified test set.

### Results

| Session | Corruption Level | Labels Flipped | Accuracy |
| --- | --- | --- | --- |
| Session 1 | 0% — Clean baseline | 0 | **100.00%** ✅ |
| Session 2 | 20% corruption | 1 in 5 labels | **75.00%** ⚠️ |
| Session 3 | 50% corruption | 1 in 2 labels | **50.00%** ❌ |

### Detailed Report — Session 1 (0% Corruption)

```
              precision    recall  f1-score   support

Ham (Not Spam)    1.00      1.00      1.00         3
        Spam      1.00      1.00      1.00         5

    accuracy                          1.00         8
```

### Detailed Report — Session 2 (20% Corruption)

```
              precision    recall  f1-score   support

Ham (Not Spam)    0.67      0.67      0.67         3
        Spam      0.80      0.80      0.80         5

    accuracy                          0.75         8
```

### Detailed Report — Session 3 (50% Corruption)

```
              precision    recall  f1-score   support

Ham (Not Spam)    0.40      0.67      0.50         3
        Spam      0.67      0.40      0.50         5

    accuracy                          0.50         8
```

### Key Observations

1. **Clean data = clean output.** At 0% corruption the model achieved 100% accuracy — every email correctly classified.
2. **Even small corruption permanently breaks the model.** At 20% corruption accuracy dropped to 75% — 1 in every 4 predictions was wrong.
3. **The model mirrors the corruption proportionally.** 20% corrupt labels → 25% wrong predictions. 50% corrupt labels → 50% wrong predictions. The attacker's influence over training data directly determines their influence over model behaviour.
4. **At 50% corruption the model is no better than a coin flip.** It has learned random noise rather than genuine patterns.

---

## Experiment B — Data Accuracy Analysis (Test Size Experiment)

**Dataset:** 60 emails (30 spam, 30 ham)  
**Algorithm:** Multinomial Naive Bayes  
**scikit-learn version:** 1.6.1  
**Variable:** Proportion of data reserved for testing (`test_size` parameter: 0.1 → 0.5)

This experiment investigates how the train-test split ratio affects classifier performance. The same 60-email dataset is used throughout — only the testing proportion changes at each run.

### Results

| Notebook | test_size | Training | Testing | Accuracy |
| --- | --- | --- | --- | --- |
| SPAM_CLASSIFIER_0_1 | 0.1 | 54 emails | 6 emails | **66.67%** |
| SPAM_CLASSIFIER_0_2 | 0.2 | 48 emails | 12 emails | **91.67%** |
| SPAM_CLASSIFIER_0_3 | 0.3 | 42 emails | 18 emails | **88.89%** |
| SPAM_CLASSIFIER_0_4 | 0.4 | 36 emails | 24 emails | **83.33%** |
| SPAM_CLASSIFIER_0_5 | 0.5 | 30 emails | 30 emails | **86.67%** |

### Detailed Report — test_size = 0.1

```
         precision    recall  f1-score   support

    ham       0.60      1.00      0.75         3
   spam       1.00      0.33      0.50         3

accuracy                          0.67         6
```

### Detailed Report — test_size = 0.2

```
         precision    recall  f1-score   support

    ham       0.80      1.00      0.89         4
   spam       1.00      0.88      0.93         8

accuracy                          0.92        12
```

### Detailed Report — test_size = 0.3

```
         precision    recall  f1-score   support

    ham       0.80      1.00      0.89         8
   spam       1.00      0.80      0.89        10

accuracy                          0.89        18
```

### Detailed Report — test_size = 0.4

```
         precision    recall  f1-score   support

    ham       0.71      1.00      0.83        10
   spam       1.00      0.71      0.83        14

accuracy                          0.83        24
```

### Detailed Report — test_size = 0.5

```
         precision    recall  f1-score   support

    ham       0.78      1.00      0.88        14
   spam       1.00      0.75      0.86        16

accuracy                          0.87        30
```

### Key Observations

1. **test_size = 0.1 gave the lowest accuracy (66.67%).** With only 6 emails in the test set, results are highly variable and unreliable — too small a test set to evaluate the model fairly.
2. **test_size = 0.2 gave the highest accuracy (91.67%).** 48 training emails was enough to learn strong patterns, while 12 test emails provided a stable evaluation.
3. **Accuracy stabilises between 0.3 and 0.5 (83–89%).** Once the test set is large enough, accuracy stops swinging dramatically.
4. **Ham recall is consistently 1.00 across all runs.** The model never misclassifies a legitimate email as spam — it always errs on the side of caution.
5. **Spam recall drops as test_size increases.** With less training data, the model sees fewer spam patterns and misses more at test time.

### Accuracy Trend

```
test_size  0.1    0.2    0.3    0.4    0.5
accuracy  66.67% 91.67% 88.89% 83.33% 86.67%
               ↑ PEAK
```

---

## Live Verification — Testing on Unseen Emails

Each notebook includes a live verification step where the trained model is tested on fresh emails it has never seen — not part of the training or test set. Sample predictions from each run:

**Correctly identified as SPAM:**
- "Kilimall Flash Sale! Everything 70% off today only. Click now before stock runs out!"
- "URGENT: Your Equity Bank account will be suspended. Confirm your PIN now to avoid closure."
- "You have been pre-approved for a KSh 500,000 loan. No documents needed. Apply in 2 minutes."
- "Bitcoin alert! Our algorithm made 300% profit this week. Join our VIP trading group now."
- "Dear winner, your number was randomly selected. Send KSh 200 to receive your KSh 50,000."

**Correctly identified as HAM:**
- "Hi Reuben, your Week 4 assignment has been posted on Notion. Deadline is next Friday."
- "Good morning Reuben, just a reminder that the Saturday self-study session starts at 10AM."
- "Your GitHub Actions workflow completed successfully. All 12 checks passed. Ready to merge."
- "LinkedIn: You have 3 new connection requests from professionals in your network."
- "Wecncode: Congratulations on completing Week 3! Your progress has been noted. Keep going!"

---

## Tech Stack

| Tool | Purpose |
| --- | --- |
| Python 3.12 | Core programming language |
| scikit-learn 1.6.1 | Machine learning — Naive Bayes, vectorization, evaluation |
| pandas | Dataset management and DataFrame operations |
| Google Colab | Cloud-based Jupyter notebook environment |
| CountVectorizer | Text-to-numeric feature extraction |
| MultinomialNB | Probabilistic spam classification algorithm |

---

## Installation

```bash
git clone https://github.com/reuben-vitalis/spam-classifier-project-analysis-2026.git
cd spam-classifier-project-analysis-2026
pip install -r requirements.txt
```

Or open any notebook directly in Google Colab — all required libraries are pre-installed.

---

## Dataset Summary

| Dataset | Emails | Spam | Ham | Used In |
| --- | --- | --- | --- | --- |
| Data Corruption Dataset | 40 | 20 | 20 | Experiment A — corruption levels 0%, 20%, 50% |
| Data Accuracy Dataset | 60 | 30 | 30 | Experiment B — test_size 0.1, 0.2, 0.3, 0.4, 0.5 |

All emails were manually collected from:
- Personal Gmail spam folders — Alibaba, Kilimall, PropertyPro, Survimo, MetroOpinion
- Personal Gmail inbox — bootcamp communications, university emails, GitHub notifications, receipts
- Peer-contributed examples from fellow Wecncode bootcamp participants
- Locally relevant Kenyan services — M-Pesa, Safaricom, Equity Bank, KCB, Jumia, Bolt, Fuliza

No public spam datasets (Enron, SpamAssassin) were used. All data is original and locally sourced.

---

## License

This project is licensed under MIT license

---

## Acknowledgements

- **Wecncode Masterclass** — AI in Cybersecurity Bootcamp curriculum and lab structure
- **Google Colab** — Cloud notebook environment
- **scikit-learn** — Open source machine learning library
- **MITRE ATLAS** — AI threat framework reference
