# LAB Assignment1-B:

## TASK1:

### 1. Generate the following NLP tasks for the following sentence manually 

Input:

a. The dog saw John in the park 

b. The little bear saw the fine fat trout in the rocky brook.

NLP Tasks:

### a. Part-of-speech (POS) tagger 

For Input1:

The: DT, dog: NN, saw: VBD, john: NN, in: IN, the: DT, park: NN
	 
For Input2:
 
The: DT, little: JJ, bear: NN, saw: VBD, the: DT, fine: JJ, fat: JJ, trout: NNS, in: IN, the: DT, rocky: JJ, 
brook: NN	


### b. Named entity recognizer (NER) 

For Input1:

dog:animal, john:person, park: place
 
For Input2:

bear - animal, trout -fish, rocky - misc, brook - water

### c. Co-reference resolution system

For Input1:

No coreference found for animals since it contains a single statement.

[CHAIN1-["The dog" in sentence 1], CHAIN2-["John in the park" in sentence 1], CHAIN3-["the park" in sentence 1]]


For Input2:

No coreference found for animals since it contains a single statement.

[CHAIN1-["The little bear" in sentence 1], CHAIN2-["the fine fat trout in the rocky brook" in sentence 1], CHAIN3-["the rocky brook" in sentence 1]]

##TASK-2

Create a NLP project for the following tasks using 

CoreNLPInput: Choose Dataset from the sheets

NLP Tasks:

a. Part-of-speech (POS) tagger

b. Named entity recognizer (NER) 

c. Co-reference resolution system 

d. Sentiment Analysis 

![](https://github.com/ROHITHKUMARN/CS5560-Rohithkumar-N-Lab/blob/master/LabAssignments/Lab%20Assignment1/Documentation/1b2A.png)

![](https://github.com/ROHITHKUMARN/CS5560-Rohithkumar-N-Lab/blob/master/LabAssignments/Lab%20Assignment1/Documentation/1B2B.png)

## Output:

Sample:

POS                                      NER

Part of speech of what:WP		Named Entity of what:O

Part of speech of do:VBP		Named Entity of do:O

Part of speech of u:FW		Named Entity of u:O

Part of speech of mean:VB		Named Entity of mean:O

Part of speech of by:IN		Named Entity of by:O

Part of speech of filing:VBG		Named Entity of filing:O

Part of speech of return:NN		Named Entity of return:O

Part of speech of with:IN		Named Entity of with:O

Part of speech of the:DT		Named Entity of the:O

### Coreferecing system:

Sample:

[CHAIN1-["one" in sentence 1], CHAIN2-["United Kingdom" in sentence 1], CHAIN3-["Warren Buffett" in sentence 1], CHAIN4-["401" in sentence 1], CHAIN5-["United States" in sentence 1, "United States" in sentence 1], CHAIN6-["Republic of" in sentence 1], CHAIN7-["Ireland Progressive tax Corporation Income tax Investment bank FairTax Income Compensation" in sentence 1], 


### SENTIMENT SCORE:

Sentiment-score of this data is negative

# TASK-3

Create a simple question answering system as an extension of the dataset and tasks done in (2).


![](https://github.com/ROHITHKUMARN/CS5560-Rohithkumar-N-Lab/blob/master/LabAssignments/Lab%20Assignment1/Documentation/QA1.png)

![](https://github.com/ROHITHKUMARN/CS5560-Rohithkumar-N-Lab/blob/master/LabAssignments/Lab%20Assignment1/Documentation/QA2.png)

![](https://github.com/ROHITHKUMARN/CS5560-Rohithkumar-N-Lab/blob/master/LabAssignments/Lab%20Assignment1/Documentation/QA3.png)

#output:

Sample:

Enter 1 to ask questions

Enter 0 to exit

1

Please enter Question....!

what location are mentioned in data

San Francisco, Los Angeles, New York, Chicago, Atlanta, CHICAGO, Denver,Dallas

Enter 1 to ask questions

Enter 0 to exit

1

Please enter Question....!

when is the price change effected date

Thursday

Enter 1 to ask questions

Enter 0 to exit

1

Please enter Question....!

who is spokes person of united airlines

Wagner, Tim








