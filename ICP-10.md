
***
# ICP 10: Sentimental Analysis

### Objective :
1)Make sure that you can run the source code.
2)Change the following hyper parameters in the source code and compare your results with the original model:
a.change the train/test ratio and compare your findings with original train/test split (70/30). Explain why you are observing these changes (if any).
b.Change the number of layers in model by adding a layer and dropping a layer (you need to do both) and compare the results with original settings.
c.Change the dropout ratio in the model and compare results with original configuration (drop out =0.5). Explain any observed changes.
d.Reduce the sampling of negative and neutral tweets and train the model again and compare it performance with original model. 
e.Change the batch size and report the difference in model performance if any. f.Report all the changes into a tabular form for easy comparison. 

## Task 1: 
Running original provided source code is shown below
![](https://github.com/tanvijain13/KDM_2021/blob/main/ICP-10/Documentation/Screen%20Shot%202021-04-13%20at%208.59.36%20PM.png)
![](https://github.com/tanvijain13/KDM_2021/blob/main/ICP-10/Documentation/Screen%20Shot%202021-04-13%20at%209.08.23%20PM.png)
![](https://github.com/tanvijain13/KDM_2021/blob/main/ICP-10/Documentation/Screen%20Shot%202021-04-13%20at%209.08.37%20PM.png)

## Task 2:
Change the following hyperparameters in the source code and compare your results with the original model

### a. Change the train/test ratio and compare your findings with the original train/test split (70/30).
Here, for train-80% and test 20%, we observed that losses are lower because of more training data. Also, the model is fitting more closely to data which is reflected in val_accuracy. The accuracy has increased from 0.9190 to 0.9298.
![](https://github.com/tanvijain13/KDM_2021/blob/main/ICP-10/Documentation/Screen%20Shot%202021-04-13%20at%209.11.37%20PM.png)
![](https://github.com/tanvijain13/KDM_2021/blob/main/ICP-10/Documentation/Screen%20Shot%202021-04-13%20at%209.12.00%20PM.png)

### b. Change the number of layers in the model by adding a layer and dropping a layer (you need to do both)
Adding a layer - drastically decreases the accuracy from 0.9190 to 0.5838. 
![](https://github.com/tanvijain13/KDM_2021/blob/main/ICP-10/Documentation/Screen%20Shot%202021-04-13%20at%209.16.52%20PM.png)
![](https://github.com/tanvijain13/KDM_2021/blob/main/ICP-10/Documentation/Screen%20Shot%202021-04-13%20at%209.17.42%20PM.png)

Removing a layer - the accuracy increases from 0.9190 to 0.9226
![](https://github.com/tanvijain13/KDM_2021/blob/main/ICP-10/Documentation/Screen%20Shot%202021-04-13%20at%209.21.27%20PM.png)
![](https://github.com/tanvijain13/KDM_2021/blob/main/ICP-10/Documentation/Screen%20Shot%202021-04-13%20at%209.21.40%20PM.png)

### c. Change the dropout ratio in the model and compare results with the original configuration (drop out = 0.6).
Changing the dropout ratio to 0.6. The accuracy has increased from 0.9190 to 0.9249.
![](https://github.com/tanvijain13/KDM_2021/blob/main/ICP-10/Documentation/Screen%20Shot%202021-04-13%20at%209.26.56%20PM.png)
![](https://github.com/tanvijain13/KDM_2021/blob/main/ICP-10/Documentation/Screen%20Shot%202021-04-13%20at%209.27.08%20PM.png)

### d. Reduce the sampling of negative and neutral tweets and train the model again and compare its performance with the original model.
Reduced value to 5000 from 1000 the accuracy decreased from 0.9190 to 0.8437.
![](https://github.com/tanvijain13/KDM_2021/blob/main/ICP-10/Documentation/Screen%20Shot%202021-04-13%20at%209.35.24%20PM.png)

### e. Change the batch size and report the difference in model performance if any.
The accuracy is decreased from 0.9190 to 0.8363 when the batch size is decreased to 128.
![](https://github.com/tanvijain13/KDM_2021/blob/main/ICP-10/Documentation/Screen%20Shot%202021-04-13%20at%209.38.10%20PM.png)

### f. Report all the changes into a tabular form for easy comparison.

![](https://github.com/tanvijain13/KDM_2021/blob/main/ICP-10/Documentation/Screen%20Shot%202021-04-13%20at%2010.20.07%20PM.png)

### VIDEO LINK - [https://youtu.be/73cqlypoODo](https://youtu.be/73cqlypoODo)