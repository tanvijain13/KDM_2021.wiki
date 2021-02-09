##  ICP Tasks
* IE: Triplet Extraction Perform triplet extraction on input sentences of your choice.
* WordNet Task:(use the nltk wordnet library provided in the source code) Perform following lexical relations:
1. Hyponym (a more specific concept)
2. Hypernym (a more general concept)
3. Meronym (denotes a part of something)
4. Holonym (denotes a membership to something)
5. Entailment (denotes how verbs are involved)

## What you have learned from the ICP?
How to use python libraries or custom code to perform the tasks like triple extraction and wordnet tasks

## What the challenge you have faced?
Faced some difficulty in creating a custom code for triple extraction since we had to use only the python libraries and not the API.

# Documentation
## Triplet Extraction using python libraries

I have implemented multiple functions to perform triplet extraction which are explained below:

**I have used Spacy library to implement triplet extraction.**
* **getSentences():** It is used to import text data and spliting the words
* **printToken():** To print word and token Example: "Twenty -> nummod"
* **isRelationCandidate():** To define all relation candidate which is used to define the given text input like: "ROOT", "adj", "attr", "agent", "amod"
* **isConstructionCandidate():** To define all construction candidate which is used to define the given text input like: "compound", "prep", "conj", "mod"
![](https://github.com/tanvijain13/KDM_2021/blob/main/ICP3/Documentation/Screen%20Shot%202021-02-08%20at%2011.06.57%20PM.png)
* **processSubjectObjectPairs():** It will pass subject, object, relation, subject construction and object contruction and print triplets of the sentence
* Printing the triplets of the given sentence.
* **processSentence():** It is used to return object pairs from the sentence by using NLP_model function.
* **printGraph():** used to plot node graph of triplets
![](https://github.com/tanvijain13/KDM_2021/blob/main/ICP3/Documentation/Screen%20Shot%202021-02-08%20at%2011.07.13%20PM.png)
### Input:
![](https://github.com/tanvijain13/KDM_2021/blob/main/ICP3/Documentation/Screen%20Shot%202021-02-08%20at%2011.07.30%20PM.png)
### Output:
Shows the triplet of the given input sentence **(subject, object,relation)**
![](https://github.com/tanvijain13/KDM_2021/blob/main/ICP3/Documentation/Screen%20Shot%202021-02-08%20at%2011.07.49%20PM.png)

## WordNet Tasks
Using the wordnet from the NLTK library.
* Printing the lemmas of the unambiguous word like "motorcar".
![](https://github.com/tanvijain13/KDM_2021/blob/main/ICP3/Documentation/Screen%20Shot%202021-02-08%20at%2011.08.07%20PM.png)
* Printing the lemma, definition and example of ambiguous words "Light" since it has many variations and can be used in different context.

![](https://github.com/tanvijain13/KDM_2021/blob/main/ICP3/Documentation/Screen%20Shot%202021-02-08%20at%2011.08.16%20PM.png)
![](https://github.com/tanvijain13/KDM_2021/blob/main/ICP3/Documentation/Screen%20Shot%202021-02-08%20at%2011.08.33%20PM.png)

### 1. Hyponym — a more specific concept
![](https://github.com/tanvijain13/KDM_2021/blob/main/ICP3/Documentation/Screen%20Shot%202021-02-08%20at%2011.08.48%20PM.png)
### 2. Hypernym — a more general concept
![](https://github.com/tanvijain13/KDM_2021/blob/main/ICP3/Documentation/Screen%20Shot%202021-02-08%20at%2011.09.00%20PM.png)
### 3. Meronym — denotes a part of something
![](https://github.com/tanvijain13/KDM_2021/blob/main/ICP3/Documentation/Screen%20Shot%202021-02-08%20at%2011.09.15%20PM.png)
### 4. Holonym — denotes a membership to something
![](https://github.com/tanvijain13/KDM_2021/blob/main/ICP3/Documentation/Screen%20Shot%202021-02-08%20at%2011.09.26%20PM.png)
### 5. Entailment — denotes how verbs are involved
![](https://github.com/tanvijain13/KDM_2021/blob/main/ICP3/Documentation/Screen%20Shot%202021-02-08%20at%2011.09.34%20PM.png)

## Video Link: [https://youtu.be/x1iz2Wcj8fo](https://youtu.be/x1iz2Wcj8fo)
