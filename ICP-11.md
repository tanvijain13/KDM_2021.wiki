## Introduction

This ICP we have to change the dataset and report the changes in the following domain :

1. Accuracy of the model
2. Describe the Data set
3. Hyper parameters that you have used
4. Any other observation that you have made

## 5. What the challenge you have faced?
I faced some challenge in finding an optimal dataset for this task.

## Documentation

I have used the fashion_mnist data set from Keras for this implementation ([Fashionmnist](https://www.kaggle.com/zalando-research/fashionmnist)

### 1. Accuracy of the model

I have got the accuracy = 0.9028 after applying multiple layers and changing some hyperparameters (discussed later)

### 2. Describing the Data set 

The [fashion MNIST](https://www.kaggle.com/zalando-research/fashionmnist) dataset of 60,000 28x28 grayscale images of 10 fashion categories. I have directly download the dataset using Keras. This data just need normalization to be performed, which has already done in the source code. I have split the data into images and labels and added the classes names for illustration as shown below:

![](https://github.com/tanvijain13/KDM_2021/blob/main/ICP-11/Documentation/Screen%20Shot%202021-04-19%20at%209.49.11%20PM.png)

**Showing the top 5 training images:**
![](https://github.com/tanvijain13/KDM_2021/blob/main/ICP-11/Documentation/Screen%20Shot%202021-04-19%20at%209.49.47%20PM.png)

### 3. Hyper parameters that you have used
Since this dataset is similar to the one used in the source code given, I have used the same hyperparameters in num_filters, filter_size, and pool_size, I have added many layers for building the model and the hyperparameter for the activation function as "relu" , adding some layers, Also, I added another hyperparameter for the batch_size, which is the number of training examples in one forward/backward. Then I changed the hyperparameter for the epochs to 50, you can see the changes as follows : 

![](https://github.com/tanvijain13/KDM_2021/blob/main/ICP-11/Documentation/Screen%20Shot%202021-04-19%20at%209.50.34%20PM.png)
![](https://github.com/tanvijain13/KDM_2021/blob/main/ICP-11/Documentation/Screen%20Shot%202021-04-19%20at%209.50.56%20PM.png)

**Summary of the model**
![](https://github.com/tanvijain13/KDM_2021/blob/main/ICP-11/Documentation/Screen%20Shot%202021-04-19%20at%209.51.09%20PM.png)

### 4. Any other observation that you have made
I have observed that the accuracy and loss changed as well. The same thing happened when I changed the epochs number to 50. While I added that, it took a little more time. 

**Model Accuracy**
![](https://github.com/tanvijain13/KDM_2021/blob/main/ICP-11/Documentation/Screen%20Shot%202021-04-19%20at%209.52.19%20PM.png)

** Model Loss**
![](https://github.com/tanvijain13/KDM_2021/blob/main/ICP-11/Documentation/Screen%20Shot%202021-04-19%20at%209.52.40%20PM.png)

I also compared the training data with validation data. I found that my model was trained well as you can see the model prediction and the labels are same as shown below:
![](https://github.com/tanvijain13/KDM_2021/blob/main/ICP-11/Documentation/Screen%20Shot%202021-04-19%20at%209.52.53%20PM.png)

 [Video Link](https://youtu.be/ZzBb08VQUhQ)


