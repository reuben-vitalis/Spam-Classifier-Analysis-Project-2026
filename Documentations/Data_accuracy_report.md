# Spam Classifier Reflection

## Overview Observation

After conducting the five spam classifier experiments using different test rates, I observed how the size and quality of datasets affect the performance of a machine learning model. My observation yielded that both the amount of training data and the quality of the testing data contribute significantly to the final accuracy of the classifier.

---

## Observations from the Experiment

The spam classifier was tested using different train-test split ratios ranging from 0.1 to 0.5. The following observations were made:

* Test rate 0.1 produced an accuracy of **66.67%**.
* Test rate 0.2 produced an accuracy of **91.67%**.
* Test rate 0.3 produced an accuracy of **88.89%**.
* Test rate 0.4 produced an accuracy of **83.33%**.
* Test rate 0.5 produced an accuracy of **86.67%**.

Among all the experiments, the **0.2 test rate** produced the highest accuracy score. This indicates that the model performed best when approximately 80% of the data was used for training and only 20% was used for testing.

---

## Possible effect of Dataset Size on Predictions

From the experiment, I learned that achieving high accuracy does not only depend on having a large quantity of data. It also depends on selecting an appropriate amount of testing data.

When the test dataset is too small, the evaluation may not represent real-world situations accurately. Similarly, when the testing dataset becomes too large, the model has less training data available, which may reduce its learning capability.

The results suggest that having more data for training while maintaining a reasonable testing dataset can improve model performance.

---

## Conclusivly 

This experiment demonstrated that both dataset quality and dataset distribution influence the performance of a spam classifier. The highest accuracy was obtained at a 0.2 test rate, suggesting that a larger training dataset improved the model's learning ability.

Overall, the experiment showed that successful machine learning models depend not only on algorithms but also on the balance and preparation of the datasets used during training and testing.