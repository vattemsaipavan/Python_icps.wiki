## **Machine Learning Concepts**

### **Objective**

To understand the Classification Algorithm, Scikit learn, and Advanced concept related to machine learning algorithms like overfitting, underfitting, cross-validation, evaluation for clustering methods.

## Software Required

* Python 3 and jupyter Notebook
* Pandas
* scikit-learn

**Implementation:**
1. Find the correlation between ‘survived’(target column) and ‘sex’ column 
     1. Read the given CSV data.
     2. Map the values of gender to 0 and 1 in order to make a comparison between the survived data and gender data.
     3. Use the "corr" function to map the correlation between the two data sets.

   Analysis of Results:
    1. If the correlation is positive it indicates that data set 1 is correlated to data 2 and the correlation is necessary.
    2. If it is neutral then there is no correlation otherwise it is negative then it is not related.   
![](https://github.com/vattemsaipavan/Python_icps/blob/master/ICP4/Documentation/q1.PNG)

2. Implement a Naïve Bayes method using the scikit-learn library
    
    1.import pandas and all the libraries.
    2.load the predictors into the x train and the target into the y train.
    3. Now use the train_test_split two split the data randomly with a test size varies between 0 and 1 and with a random state of 0.(Default random state).
    4. Now create an instance of the Gaussian distribution and calculate the accuracy score using the test data.
    5. Now the predicted y data set can be calculated using the gaussian. predict function.
    6. Now plot the classification report with the target test data and target predicted data.
    7. The output represents the targets and the attributes(precision, recall,f1_score, and support) that determines the efficiency of the model.
![](https://github.com/vattemsaipavan/Python_icps/blob/master/ICP4/Documentation/q2.PNG)
![](https://github.com/vattemsaipavan/Python_icps/blob/master/ICP4/Documentation/q2.2.PNG)

3.  Implement linear SVMmethodusing scikit library
![](https://github.com/vattemsaipavan/Python_icps/blob/master/ICP4/Documentation/q3.PNG)
![](https://github.com/vattemsaipavan/Python_icps/blob/master/ICP4/Documentation/q3.3.PNG)

