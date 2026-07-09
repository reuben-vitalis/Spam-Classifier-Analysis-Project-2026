# Data Corruption Analysis

## Overview

This experiment investigates how **label corruption (data poisoning)** affects the performance of an AI spam classifier.

Using the same spam classification model, different levels of corruption were intentionally introduced into the training dataset to observe how incorrect labels influence the model's learning process and prediction accuracy.

Rather than changing the machine learning algorithm, only the quality of the training data was modified. This demonstrates that even a well-performing spam classifier becomes unreliable when trained on corrupted data.

---

## Objective

The objectives of this experiment were to:

- Investigate how corrupted training labels affect the performance of an AI spam classifier.
- Measure how increasing levels of label corruption reduce prediction accuracy.
- Demonstrate that machine learning models learn directly from the data they are provided, whether the data is correct or incorrect.
- Understand how the quality of training data influences the reliability of spam classification.
- Determine why protecting training datasets is essential when developing accurate and trustworthy spam detection systems.

This experiment was conducted because a spam classifier is only as effective as the data used to train it. If spam emails are incorrectly labelled as legitimate emails, or legitimate emails are labelled as spam, the classifier learns incorrect patterns and begins making inaccurate predictions. Understanding this relationship helps demonstrate why maintaining high-quality training data is fundamental to building dependable machine learning models.

---

## Dataset

The experiment used a custom dataset consisting of:

- **40 emails**
- **20 legitimate (ham) emails**
- **20 spam emails**

The dataset was created manually using:

- Spam emails collected from personal Gmail spam folders.
- Legitimate emails collected from personal inboxes.
- Real email examples contributed by close friends.

No public datasets were used.

---

## Machine Learning Pipeline

Each experiment followed the same workflow:

1. Import required Python libraries.
2. Load the email dataset.
3. Split the dataset into training and testing sets using:

```python
train_test_split(random_state=42)
```

4. Convert email text into numerical features using:

```python
CountVectorizer()
```

5. Train the classifier using:

```python
MultinomialNB()
```

6. Evaluate model performance using:

- Accuracy Score
- Precision
- Recall
- F1 Score
- Classification Report

The only variable changed throughout the experiment was the percentage of corrupted training labels.

---

## Experimental Setup

Three experiments were performed.

| Session | Label Corruption | Accuracy |
|---------|------------------|----------|
| Session 1 | 0% (Clean Data) | **100%** |
| Session 2 | 20% Corruption | **75%** |
| Session 3 | 50% Corruption | **50%** |

---

## Experiment Summary

### Session 1 — Clean Dataset (0%)

The classifier was trained using correctly labelled emails.

**Result**

- Accuracy: **100%**

The model correctly classified every email, demonstrating that clean and accurately labelled data enables a spam classifier to learn meaningful patterns and distinguish effectively between legitimate and unwanted emails.

---

### Session 2 — Moderate Corruption (20%)

Twenty percent of the training labels were deliberately flipped before training.

**Result**

- Accuracy: **75%**

Although only a small proportion of the labels were corrupted, the classifier experienced a noticeable reduction in performance, showing that even limited data poisoning can significantly affect spam detection accuracy.

---

### Session 3 — Heavy Corruption (50%)

Half of the training labels were deliberately corrupted.

**Result**

- Accuracy: **50%**

The classifier performed no better than random guessing, demonstrating that severe corruption of the training data completely undermines the model's ability to distinguish spam from legitimate emails.

---

## Key Observations

Several important findings emerged from the experiment.

### 1. Clean data produces reliable spam detection

When the classifier was trained using correctly labelled emails, it achieved perfect prediction accuracy. This confirms that high-quality datasets enable the model to learn the distinguishing characteristics of spam and legitimate emails effectively.

---

### 2. Small amounts of corruption significantly reduce performance

Introducing only 20% label corruption reduced the classifier's accuracy from 100% to 75%. This demonstrates that relatively minor changes to the training labels can substantially affect the reliability of spam detection.

---

### 3. The classifier learns exactly what it is taught

The spam classifier was unable to recognise that some training labels had been intentionally corrupted. Instead, it learned the incorrect information and confidently reproduced those mistakes during prediction. This shows that machine learning models depend entirely on the quality of their training data.

---

## Cybersecurity Perspective

This experiment demonstrates how a **data poisoning attack** could compromise a spam classifier.

Instead of attacking the spam filtering algorithm directly, an attacker could manipulate the training dataset by intentionally mislabelling spam emails as legitimate emails or legitimate emails as spam. The classifier would then learn incorrect patterns and begin making poor classification decisions.

As a result:

- Spam emails could bypass the spam filter and reach users' inboxes.
- Legitimate emails could be incorrectly quarantined or deleted.
- Users may lose confidence in the reliability of the spam filtering system.
- Organisations could become more vulnerable to phishing, malware distribution, business email compromise, and other email-based cyberattacks.

This demonstrates that protecting the integrity of training data is just as important as protecting the machine learning model itself. A spam classifier can only provide reliable protection when it is trained using accurate and trustworthy data.

---

## Real-World Example

A similar attack against a university grading AI system could have severe consequences.

If historical student records were intentionally relabelled before training:

- Students who failed could be predicted as passing.
- Students who passed could be predicted as failing.
- Academic decisions would become unreliable.
- Institutional reputation could suffer significant damage.
- Students could experience serious academic, emotional, and psychological consequences.

The experiment demonstrates how compromised training data can affect real-world decision-making systems.

---

## Key Lesson Learned

This experiment demonstrated that a spam classifier is only as trustworthy as the data used to train it.

Even the most effective machine learning algorithm cannot compensate for corrupted training data. As label corruption increased, the classifier's ability to correctly distinguish spam from legitimate emails deteriorated significantly.

Developing reliable spam detection systems therefore requires protecting the entire machine learning pipeline, including:

- Data collection
- Data labelling
- Dataset storage
- Access control
- Dataset validation
- Training data integrity

An attacker does not necessarily need to compromise the spam classifier itself. Manipulating the training data can be enough to influence every prediction the classifier makes.

**Garbage in. Garbage out.**

---

## Technologies Used

- Python
- Google Colab
- Pandas
- Scikit-learn
- CountVectorizer
- Multinomial Naive Bayes