[Video Link](https://youtu.be/aizJmpqLfbY)## In this ICP we have used LSTM technique to predict stocks price.

## ICP Tasks

### For this ICP we used a text data to train the model for text generation, however RNN (including LSTM) are well known for time series data.
### Find a time series data (for example a company’s stock report etc.) and create an RNN (or LSTM) to train on that data and make predictions (for example predicting the stocks for that company).
### This will be a supervised regression problem, so compare the model prediction with actual values and report on model performance (accuracy and other evaluation parameters).

## What challenge you have faced?
No challenges faced in fetching data from Yahoo Finance.

## Documentation
Used yfinance and yahoofinancials library to download stock data of AMZN (Amazon). Also used other libraries i.e. sklearn, keras (LSTM, sequential etc). Download stock data directly in pd data frame is really easy using the yahoo finance library's download function.

![](https://github.com/tanvijain13/KDM_2021/blob/main/ICP-12/Documentation/Screen%20Shot%202021-04-26%20at%209.31.28%20PM.png)

Configured the LSTM model of 4 layers with 20% dropout after each layer. Then the model is complied using sgd optimizer and loss with mean squared error. Training model for 30 epochs with batch_size of 16.

![](https://github.com/tanvijain13/KDM_2021/blob/main/ICP-12/Documentation/Screen%20Shot%202021-04-26%20at%209.33.16%20PM.png)

Download next year i.e. 2018-2019 Amazon stock data for testing. Also preprocess that data by joining data in 60 size, when the model training is complete.

![](https://github.com/tanvijain13/KDM_2021/blob/main/ICP-12/Documentation/Screen%20Shot%202021-04-26%20at%209.34.48%20PM.png)

Here is final output comapring predicted stock price close and actual stock input. Here we can see prediction don't have sudden peak and lows but real data have. Also prediction data tents to follow to actual data in smooth curve is 1 or 2 day of lag in prediction.

![](https://github.com/tanvijain13/KDM_2021/blob/main/ICP-12/Documentation/Screen%20Shot%202021-04-26%20at%209.34.01%20PM.png)

Video Link 
