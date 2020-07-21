## **Deep Learning Machine Learning Concepts**


### **Objective**

In this lesson, going to discuss types of ANNsand Recurrent Neural Network.

***

## Use Case Description:
* Sentiment Analysis on the Twitterdatase


***

## Software Required

* Python 3 and Googlecolab
* Pandas
* Keras
* TensorFlow



***

**Implementation:**

**1. Save the model and use the saved model to predict on new text data (ex, “A lot of good things are happening. We are respected again throughout the world, and that's a great thing.@realDonaldTrump”)** 


* Reading the data Set Sentiment.CSV and later cleaning the data

![](https://github.com/vattemsaipavan/Python_icps/blob/master/DL_ICP12/Documentation/t1.1.png)

* Tokenizing the data and building the model LSTM

![](https://github.com/vattemsaipavan/Python_icps/blob/master/DL_ICP12/Documentation/t1.2.png)

* Here we converting the Sentiment column to numeric data and training the model

![](https://github.com/vattemsaipavan/Python_icps/blob/master/DL_ICP12/Documentation/t1.3.png)

* In this we are storing the model in JSON file and weights in HDF5 and later reading those files to predict the given text

![](https://github.com/vattemsaipavan/Python_icps/blob/master/DL_ICP12/Documentation/t1.4.png)

* In this we are predicting the given text and implementing the sentiment analysis

![](https://github.com/vattemsaipavan/Python_icps/blob/master/DL_ICP12/Documentation/t1.5.png)


Note:
The conclusion of the sentiment analysis is the tweet is positive with 0.5 and negative with 0.4 and neutral with 0.07

***


**2.Apply GridSearchCV on the Sentiment dataset**

* Reading the data Set Sentiment.CSV and later cleaning the data

![](https://github.com/vattemsaipavan/Python_icps/blob/master/DL_ICP12/Documentation/t2.1.png)

* we converting the Sentiment column to numeric data and training the model

![](https://github.com/vattemsaipavan/Python_icps/blob/master/DL_ICP12/Documentation/t2.2.png)

* Here we are doing hyperparameter optimization using a grid search and displaying the results

![](https://github.com/vattemsaipavan/Python_icps/blob/master/DL_ICP12/Documentation/t2.3.png)



***


**3. Apply the code on spam data set**

* Reading the data Set spam.CSV and later cleaning and tokenizing the data 

![](https://github.com/vattemsaipavan/Python_icps/blob/master/DL_ICP12/Documentation/t3.1.png)

* Building the LSTM model and printing the summary

![](https://github.com/vattemsaipavan/Python_icps/blob/master/DL_ICP12/Documentation/t3.2.png)
![](https://github.com/vattemsaipavan/Python_icps/blob/master/DL_ICP12/Documentation/t3.3.png)

* Printing the results
![](https://github.com/vattemsaipavan/Python_icps/blob/master/DL_ICP12/Documentation/t3.4.png)


***


**Video Link-[https://umkc.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=f0a935dc-82f4-4616-89ce-abff0130e330](https://umkc.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=f0a935dc-82f4-4616-89ce-abff0130e330)**