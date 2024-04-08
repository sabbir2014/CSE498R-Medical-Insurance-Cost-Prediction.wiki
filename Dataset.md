## Dataset Acquisition
The dataset was compiled by collecting data of 1338 people’s family status, personality 
and health condition of four regions in USA.


## Dataset Preprocessing
In our dataset the features named Sex, Smoker and Region have categorical values. We 
need to replace those categorical values into numerical values so that they can be used for 
training the model. We filled the missing values of any column using interpolation. the 
conversion of categorical feature values into numeric values is given in Table 1.

![Screenshot (5)](https://github.com/sabbir2014/CSE498R-Medical-Insurance-Cost-Prediction/assets/86962601/a20b613e-e098-4ff5-846a-13877df0c30b)

## Dataset Splitting
We divided the original dataset into two sets. A train set consisting 80% of the data and a 
test set consisting 20% of the data respectively. After data preprocessing there remained 
1338 of instances where 1070 of instances remained in the training set and 268 of instances 
remained in the test set.

## Feature Engineering
In terms of machine learning feature engineering means the process to check the correlation 
between feature and eliminate one of the features who are highly correlated with each other 
in order to enhance the performance oh machine learning algorithms. In our dataset there 
is no feature that is highly correlated with other features. We set the threshold value at 
85%. The correlation matrix is given in Figure 2.

![Screenshot (6)](https://github.com/sabbir2014/CSE498R-Medical-Insurance-Cost-Prediction/assets/86962601/5d8f9aac-0e90-40c5-bec1-74c335e521c7)


