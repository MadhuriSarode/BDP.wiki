## Madhuri Sarode : 24

# Apache SparkMLIB

MLlib is Spark’s scalable machine learning library consisting of common learning algorithms and utilities, including classification, regression, clustering, collaborative filtering, dimensionality reduction, as well as underlying optimization primitives.

MLlib is Spark’s machine learning (ML) library's goal is to make practical machine learning scalable and easy. At a high level, it provides tools such as:

1.ML Algorithms: common learning algorithms such as classification, regression, clustering, and collaborative filtering
2.Featurization: feature extraction, transformation, dimensionality reduction, and selection
3.Pipelines: tools for constructing, evaluating, and tuning ML Pipelines
4.Persistence: saving and load algorithms, models, and Pipelines
5.Utilities: linear algebra, statistics, data handling, etc.

***


**### Task 1 : Classification**

**Naïve Bayes**

Naive Bayes is a simple multiclass classification algorithm with the assumption of independence between every pair of features. Naive Bayes can be trained very efficiently. Within a single pass to the training data, it computes the conditional probability distribution of each feature given label, and then it applies Bayes’ theorem to compute the conditional probability distribution of label given an observation and use it for prediction.
NaiveBayes implements multinomial naive Bayes. It takes an RDD of LabeledPoint and an optional smoothing parameter lambda as input, an optional model type parameter (default is “multinomial”), and outputs a NaiveBayesModel, which can be used for evaluation and prediction.
Bayes’ Theorem is stated as: P(h|d) = (P(d|h) * P(h)) / P(d)


![](https://github.com/MadhuriSarode/BDP/blob/master/ICP14/Documentation/File-Naive2.png)
![](https://github.com/MadhuriSarode/BDP/blob/master/ICP14/Documentation/File-Naive3.png)
![](https://github.com/MadhuriSarode/BDP/blob/master/ICP14/Documentation/File-Naive4.png)
![](https://github.com/MadhuriSarode/BDP/blob/master/ICP14/Documentation/File-Naive5.png)
![](https://github.com/MadhuriSarode/BDP/blob/master/ICP14/Documentation/File-Naive7.png)
![](https://github.com/MadhuriSarode/BDP/blob/master/ICP14/Documentation/File-Naive1.png)

