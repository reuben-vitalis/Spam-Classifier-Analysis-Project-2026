# Lab Reflection — What Corrupting the Data Taught Me About AI Security?

## The Experiment: Spam Classifier with Label Corruption

This week I built and ran a spam classifier using scikit-learn in Google Colab. The model was trained on 40 emails — 20 spam and 20 legitimate (ham) — and tested across three sessions with increasing levels of label corruption.

| Session | Corruption Level | Accuracy |
| --- | --- | --- |
| 1 | 0% — Clean data | 100% ✅ |
| 2 | 20% — Mild corruption | 75% ⚠️ |
| 3 | 50% — Heavy corruption | 50% ❌ |

These are not simulated numbers. These are the actual results i got from running the experiment.

---

## What I Observed — Three Key Findings

### Finding 1: Clean data produces perfect results
At 0% corruption the model achieved 100% accuracy. It correctly identified every spam and every legitimate email in the test set. This to me confirms the foundational principle: give a model clean, correctly labeled data and it learns correctly.

### Finding 2: Even small corruption breaks the model permanently
At 20% corruption — just 1 in 5 labels flipped — accuracy dropped from 100% to 75%. That means 1 in every 4 predictions was now wrong. What struck me most is that this drop is immediate and irreversible. Once corrupted data enters the training process, the model can never recover to 100% accuracy on that training run. A small amount of poison contaminates the entire output.

### Finding 3: The model mirrors the corruption exactly
This was my most important observation from the experiment. At 50% corruption, accuracy dropped to exactly 50% — no better than a random coin flip. The pattern is as precise as:

- 0% corruption → 0% error rate
- 20% corruption → 25% error rate
- 50% corruption → 50% error rate

The model does not fight the corruption. It learns from it faithfully, so that whatever it is taught — correct or corrupted — it reproduces at scale with full confidence. This means the attacker's level of influence over the training data directly determines their level of influence over the model's behavior.

---

## The Real-World Risk: Moi University Grading AI system

To understand why this matters beyond a spam filter, i consider a scenario close to home — an example of an AI system trained to predict academic outcomes at Moi University.

The model trains on years of historical student data — assignment scores, CAT results, attendance, and final grades — all labeled "passed" or "failed." Now if someone with access to that training data deliberately corrupts the labels. Students who failed are recorded as having passed. Students who passed are recorded as having failed.

**The double effect creates two categories of victims:**

**Category 1 — Students who failed but are recorded as passing** graduate with qualifications they did not earn. They enter the workforce carrying knowledge gaps their transcripts do not reveal. Over time employers notice the pattern. Moi University's reputation collapses. External auditors investigate. Licenses face scrutiny. The damage — financial, legal, and reputational — is catastrophic. And throughout all of it, the real problem remains internal: corrupted training data that nobody fixed.

**Category 2 — Students who passed but are recorded as failing** face a crisis of identity. They are forced to doubt themselves, their study methods, and their future. Parental pressure compounds the confusion. With no rational explanation for what the system is telling them, these students face genuine psychological breakdown — PTSD, severe depression, and in the most tragic cases, suicide. Data corruption seizes to just be a technical failure but now it becomes a human crisis.

**Category 3 — Behavioral corruption flows downstream.** When other students observe that failing is being rewarded with passing grades, they adapt rationally to what the system appears to reward — without knowing the system is corrupted. Dishonest behavior spreads. Academic integrity collapses. All because of flipped labels in a training dataset.

---

## CIA Triad Mapping

| Pillar | How It Is Broken |
| --- | --- |
| **Confidentiality** | Unauthorized actor accessed and modified training data — private academic records tampered with |
| **Integrity** | Every output the model produces is built on a corrupted foundation — data can no longer be trusted |
| **Availability** | The system keeps running and looks normal — but producing wrong results is worse than being down |

---

## The Core Lesson

The spam classifier experiment proved something that goes far beyond email filtering. A model is only as trustworthy as the data it was trained on.

No algorithm is sophisticated enough to compensate for corrupted training data. The experiment showed this precisely — at 50% corruption, a state-of-the-art Naive Bayes classifier became a coin flip. It did not degrade gracefully. It failed completely, confidently, and consistently.

The implication for AI security is clear: securing an AI system means securing the entire pipeline — not just the model, but the data collection, the labeling process, the storage of training datasets, and the access controls that determine who can modify them.

An attacker who cannot break the model directly can still break it by corrupting what it learned from. And the model will then deliver wrong results at scale — without triggering any alarms, without anyone knowing, for as long as it runs.

**Garbage in. Garbage out. Every single time.**