## ICP Tasks

### Create 5 separate text files containing text data (blogs,news articles etc)and perform the following Tasks:
1. Find out the top10 TF-IDF words for the above input
2. Find out the top10 TF-IDF words for the lemmatized input
3. Find out the top10TF-IDF words for the n-gram based input
### Write a simple spark program to read a dataset and find the W2V similar words (words with higher cosine similarity) for the Top10 TF-IDF Words
1. Try without NLP
2. Try with Lemmatization
3. Try with NGrams

## What you have learned from the ICP?
I learned about the implementation of TFIDF, IDF and its use in the text analysis and data science. 

## What the challenge you have faced?
The ICP took me a lot of time to complete because of so many tasks. 

# Documentation
## Create 5 separate text files containing text data (blogs,news articles etc) and perform the following Tasks: Importing 5 text files (Blogs, Articles, etc) and reading them

Created 5 text file and stored them in five different variables
![](https://github.com/tanvijain13/KDM_2021/blob/main/ICP5/Documentation/Screen%20Shot%202021-02-22%20at%2010.58.28%20PM.png)

### 1. Find out the top10 TF-IDF words for the above input
* First I have slitted the text files and removed all the duplicate words and left with 426 unique words.
![](https://github.com/tanvijain13/KDM_2021/blob/main/ICP5/Documentation/Screen%20Shot%202021-02-22%20at%2010.59.42%20PM.png)

* I have created dictionary of words for all 5 documents
![](https://github.com/tanvijain13/KDM_2021/blob/main/ICP5/Documentation/Screen%20Shot%202021-02-22%20at%2011.00.08%20PM.png)

* Then removing all the stop words using NLTK stopwords library and calculating the Term Frequency for each document by using computeTF function
![](https://github.com/tanvijain13/KDM_2021/blob/main/ICP5/Documentation/Screen%20Shot%202021-02-22%20at%2011.00.47%20PM.png)

* Printing the Term frequencies of the 5 documents
![](https://github.com/tanvijain13/KDM_2021/blob/main/ICP5/Documentation/Screen%20Shot%202021-02-22%20at%2011.01.10%20PM.png)

* Inverse Data Frequency (IDF): The log of the number of documents divided by the number of documents that contain the word w.
![](https://github.com/tanvijain13/KDM_2021/blob/main/ICP5/Documentation/Screen%20Shot%202021-02-22%20at%2011.02.05%20PM.png)
* Printing top TF-IDF words for the above input
![](https://github.com/tanvijain13/KDM_2021/blob/main/ICP5/Documentation/Screen%20Shot%202021-02-22%20at%2011.04.13%20PM.png)

### 2. Find out the top10 TF-IDF words for the lemmatized input
* Using word tokenizer to tokenize words in all 5 documents and WordNetLemmatizer() to lemmatize all words in all 5 wordslist
![](https://github.com/tanvijain13/KDM_2021/blob/main/ICP5/Documentation/Screen%20Shot%202021-02-22%20at%2011.04.56%20PM.png)

* Calculating the TFIDF values of lemmatized text data and printing the final result in form of data frame (df)
![](https://github.com/tanvijain13/KDM_2021/blob/main/ICP5/Documentation/Screen%20Shot%202021-02-22%20at%2011.05.16%20PM.png)

### 3. Find out the top10 TF-IDF words for the n-gram based input
* Converting all documents into lists, removing the duplicates again and the unique words are now 728
* then creating the dictionary of all the 5 documents
![](https://github.com/tanvijain13/KDM_2021/blob/main/ICP5/Documentation/Screen%20Shot%202021-02-22%20at%2011.24.02%20PM.png)

* TFIDF of the n grams are calculated:
![](https://github.com/tanvijain13/KDM_2021/blob/main/ICP5/Documentation/Screen%20Shot%202021-02-22%20at%2011.24.36%20PM.png)

## Write a simple spark program to read a dataset and find the W2V similar words (words with higher cosine similarity) for the Top10 TF-IDF Words

###  1. Try without NLP
* Importing pyspark and all the important libraries
* Performing this task on the 3rd text document and importing the text document as SparkContext
![](https://github.com/tanvijain13/KDM_2021/blob/main/ICP5/Documentation/Screen%20Shot%202021-02-22%20at%2011.25.49%20PM.png)
* Stoped the Spark Context by using sc.stop() and here are the the results
![](https://github.com/tanvijain13/KDM_2021/blob/main/ICP5/Documentation/Screen%20Shot%202021-02-22%20at%2011.26.01%20PM.png)

### 2. Try with Lemmatization
* Importing the text document (text3.txt) using SparkContext and WordNet Lemmatizer is used for lemmatizing the words.
* Calculated the TF-IDF value of the given document and displayed the result.
![](https://github.com/tanvijain13/KDM_2021/blob/main/ICP5/Documentation/Screen%20Shot%202021-02-22%20at%2011.26.23%20PM.png)
![](https://github.com/tanvijain13/KDM_2021/blob/main/ICP5/Documentation/Screen%20Shot%202021-02-22%20at%2011.26.33%20PM.png)

### 3. Try with n-Grams
* Importing all the important libraries and preprocessing the input document.
* n-grams are created using vectorizer and printed all features and using TfidfVectorizer() to display the scores of the given n-grams

![](https://github.com/tanvijain13/KDM_2021/blob/main/ICP5/Documentation/Screen%20Shot%202021-02-22%20at%2011.26.45%20PM.png)
* The top 10 ranking features with term and rank are printed as follows:- 
![](https://github.com/tanvijain13/KDM_2021/blob/main/ICP5/Documentation/Screen%20Shot%202021-02-22%20at%2011.26.56%20PM.png)









