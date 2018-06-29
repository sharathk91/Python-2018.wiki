**Team ID:** 18

**Name:** Sharath Koppu, **Class ID:** 16

**Name:** Madhukar Reddy, **Class ID:** 37

**Lab Assignment 2**

[Youtube Video](https://youtu.be/W4lVJ1UZvqY)

**Introduction**
The following report is about the python Machine learning Algorithm techniques that includes Numpy, SciKit, Clustering, classification & regression Techniques.

**Objectives**

* The main features in the list involves Linear Discrimination, logistic Regression, Support Vector machines and Natural Language Processing Algorithms

* First program is about the Linear & Logistic Regression techniques that includes the differences

* Second program is about the Support vector Machine Classification Technique

* Third program is about the Natural Language Processing that shows the Tokenization, Lemmatization, Stemming, NER and POS for the text data

* Fourth program is about the K Nearest Neighbours Classification Technique

**Question1**

1. Linear & Logistic Regression

**Approach**

All the packages for Linear and logistic regression has been imported.Then the model is defined and trained over the training data.Here Irsis data set has been taken from the python package and then the accuracy of the model is predicted from the test data 

![Linear & Logistic](https://raw.githubusercontent.com/sharathk91/Python-2018/master/LabAssignment2/Documentation/LDA.png)

**Differences**

* In Linear Discrimination Analysis, computation of coefficient is easier to calculate than that of Logistic Regression

* LR makes no assumptions on how the data is distributed however LDA makes assumptions on normally distributed variables

* LDA is used for categorization and LR is used to get odd ratio of variables

* Accuracy is more in LDA than compared to LR because LDA focuses on two variables where as LR concentrates on multi valued variables

2. Support vector Machine

**Approach**

SVM module is imported and then the SVM model is defined with the training data of Iris dataset and then the model is predicted with the test data.

![SVM](https://raw.githubusercontent.com/sharathk91/Python-2018/master/LabAssignment2/Documentation/SVM.png)

![SVM_1](https://raw.githubusercontent.com/sharathk91/Python-2018/master/LabAssignment2/Documentation/SVM_1.png)

* Linear kernel is best compared to RBF kernel because Linear kernel has more accuracy than RBF kernel and accuracy also depends on Random_state numerical

* In generally linear kernel works when the features are comparatively more and RBF works better when the features are comparatively smaller


3. Natural Language Processing

**Approach**

Sample text file is read from the user and then the NLP methods are applied on each and every word present in the text file. All the NLP methods has been taken from the python library.

![NLp_1](https://raw.githubusercontent.com/sharathk91/Python-2018/master/LabAssignment2/Documentation/lemm.png)

![NLP_2](https://raw.githubusercontent.com/sharathk91/Python-2018/master/LabAssignment2/Documentation/lemm_1.png)

![NLP_3](https://raw.githubusercontent.com/sharathk91/Python-2018/master/LabAssignment2/Documentation/lemm_2.png)

4. K Nearest Neighbours

**Approach**

KNN module is imported from package and then a model is defined with the training dataset and is then predicted with the test data to get the accuracy of the model. 

* K=1

![KNN_1](https://raw.githubusercontent.com/sharathk91/Python-2018/master/LabAssignment2/Documentation/kmean_1.png)

* K=60

![KNN_2](https://raw.githubusercontent.com/sharathk91/Python-2018/master/LabAssignment2/Documentation/kmean_2.png)

* When the k value increases, the model will better fit into the training data and get the accurate results while compared to the less k value. The K value has more affect on the test data and hence there is a variations in the accuracy. 

**Datasets**

* For the first two & last questions, i have used Iris Datasets from the python package.

* For the third question, i have taken sample paragraph as the input file which can be found in the source folder

**Parameters**

* For all the machine learning algorithms, test data is passed as 20% and training data is passed as 80%

**Conclusion**

We have learned some of the Applications of Python in Machine Learning & Natural Language Processing that includes its packages and modules.

**References**

* https://stackoverflow.com/

* https://www.analyticsvidhya.com/ 
