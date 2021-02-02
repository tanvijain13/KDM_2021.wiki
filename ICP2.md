##  Performing NLP tasks on the given input text
* Part-of-speech (POS) tagger
* Named entity recognizer (NER)
* Co-reference resolution
* Lemmatization
* Parsing

## What have I learned?
I have learned how to implement NLP tasks like Part-of-speech (POS) taggerb, Named entity recognizer (NER), Co-reference resolution, Lemmatization, Parsing using the python libraries (nltk, genism, textbolb, etc)

## Documentation
### Input: 
![](https://github.com/tanvijain13/KDM_2021/blob/main/ICP2/Documentation/Screen%20Shot%202021-02-01%20at%207.45.57%20PM.png)

### Task 1: Part-of-speech (POS) tagger
1. Using word_tokenize function to tokenize all the words 
2. Using pos_tag which processes a sequence of words, and attaches a part of speech tag to each word

![](https://github.com/tanvijain13/KDM_2021/blob/main/ICP2/Documentation/Screen%20Shot%202021-02-01%20at%207.47.20%20PM.png)

### Task 2: Named entity recognizer (NER)
1. I am using "en_core_web_sm" which is a spaCy’s trained pipeline that can be installed as Python packages.
2. Then printing the word and the type of entity is belongs to by "X.ent_type_"

![](https://github.com/tanvijain13/KDM_2021/blob/main/ICP2/Documentation/Screen%20Shot%202021-02-01%20at%207.47.37%20PM.png)

### Task 3: Lemmatization
1. Using the Textblob library for processing the data 
2. Using lemmatize() for performing lemmatization on each word of the input sentence
![](https://github.com/tanvijain13/KDM_2021/blob/main/ICP2/Documentation/Screen%20Shot%202021-02-01%20at%207.48.20%20PM.png)

### Task 4: Co-Reference Resolution
1. I have used "neuralcoref" pipeline extension which annotates and resolves coreference clusters using a neural network from [https://github.com/huggingface/neuralcoref](https://github.com/huggingface/neuralcoref)
2. The output contains the Name and co-reference of input text and pronouns and their reference noun.
![](https://github.com/tanvijain13/KDM_2021/blob/main/ICP2/Documentation/Screen%20Shot%202021-02-01%20at%207.51.09%20PM.png)
![](https://github.com/tanvijain13/KDM_2021/blob/main/ICP2/Documentation/Screen%20Shot%202021-02-01%20at%207.53.29%20PM.png)
![](https://github.com/tanvijain13/KDM_2021/blob/main/ICP2/Documentation/Screen%20Shot%202021-02-01%20at%207.53.39%20PM.png)

### Task 5: Parsing
1. For parsing I am using "Berkeley Neural Parser" which is a high-accuracy parser with models for 11 languages, implemented in Python.
2. It has a component which can be integrated with space since it is can be used with both space and nltk, here I am using it with space.
3. using .parse_string the input string is parsed 

![](https://github.com/tanvijain13/KDM_2021/blob/main/ICP2/Documentation/Screen%20Shot%202021-02-01%20at%209.03.28%20PM.png)

## Video Link: 
[https://youtu.be/fLhehC-Swn0](https://youtu.be/fLhehC-Swn0)

