## **Deep Learning Machine Learning Concepts**

### **Objective**

In this lesson, going to discuss types of ANNsand Recurrent Neural Network and applying Sentiment Analysis on the IMDb dataset

***


## Software Required

* Python 3 and jupyter Notebook
* Pandas
* Keras
* TensorFlow


***

**Implementation:**

**1. In the code provided, there are three mistakes which stops the code to get run successfully; find those mistakes and explain why they need to be corrected to be able to get the code run** 

* The input_dim is not initialized initially. So I have modified and changed to 2000
* In the hidden layers Dense(2, activation=' sigmoid') where changing number of the neuron to 2 as we have only two labels Pos and Neg

By doing these changes you can able to run the program and evaluate the model
![](https://github.com/vattemsaipavan/Python_icps/blob/master/DL_ICP10/Documentation/Task1.PNG)


***

**2. Add embedding layer to the model, did you experience any improvement**

* By adding the embedding layer you can able to improve the model evaluation

![](https://github.com/vattemsaipavan/Python_icps/blob/master/DL_ICP10/Documentation/Task2.PNG)


***
**3.Apply the codeon 20_newsgroup data set**

![](https://github.com/vattemsaipavan/Python_icps/blob/master/DL_ICP10/Documentation/Task3.PNG)

***

**4.Plot the loss and accuracy using history object**

![](https://github.com/vattemsaipavan/Python_icps/blob/master/DL_ICP10/Documentation/Task4.PNG)

***

**5.Predict over one sample of data and check what will be the prediction for that**
![](https://github.com/vattemsaipavan/Python_icps/blob/master/DL_ICP10/Documentation/Task5.PNG)


***

**Video Link - [https://umkc.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=08589fb6-bcec-4915-8bbd-abf8015926be](https://umkc.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=08589fb6-bcec-4915-8bbd-abf8015926be)**

