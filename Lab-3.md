# Lab -3 Assignment

##  1.In Class Question 

Generate the output (changes or transformations in the data) manually when the following tasks are applied on the input text. 

Show your output in details.

Input: 

Doc#1: The dog saw John in the park

Doc#2: The little bear saw the fine fat trout in the rocky brook.

Doc#3: The dog started chasing John.

Doc#4: The little bear caught a fish in the rocky brook.

### Tasks:

### a.Find out the top TF-IDF words for the above input

fine 0.9162907318741551

started 0.9162907318741551

park 0.9162907318741551

John. 0.9162907318741551

fat 0.9162907318741551

caught 0.9162907318741551

chasing 0.9162907318741551

fish 0.9162907318741551

a 0.9162907318741551

trout 0.9162907318741551

John 0.9162907318741551

rocky 0.5108256237659907

little 0.5108256237659907

saw 0.5108256237659907

brook. 0.5108256237659907

bear 0.5108256237659907

dog 0.5108256237659907

in 0.22314355131420976

the 0.22314355131420976

The 0.0

### b.Find out the top TF-IDF words for the lemmatized input

fine 0.9162907318741551

park 0.9162907318741551

fat 0.9162907318741551

catch 0.9162907318741551

fish 0.9162907318741551

chase 0.9162907318741551

start 0.9162907318741551

a 0.9162907318741551

trout 0.9162907318741551

see 0.5108256237659907

rocky 0.5108256237659907

little 0.5108256237659907

brook 0.5108256237659907

John 0.5108256237659907

bear 0.5108256237659907

dog 0.5108256237659907

. 0.22314355131420976

in 0.22314355131420976

the 0.0

### c.Find out the top TF-IDF words for the n-gram based input

fat trout 0.9162907318741551

caught a 0.9162907318741551

bear caught 0.9162907318741551

fine fat 0.9162907318741551

the park 0.9162907318741551

the fine 0.9162907318741551

dog saw 0.9162907318741551

trout in 0.9162907318741551

saw the 0.9162907318741551

bear saw 0.9162907318741551

started chasing 0.9162907318741551

a fish 0.9162907318741551

John in 0.9162907318741551

fish in 0.9162907318741551

saw John 0.9162907318741551

dog started 0.9162907318741551

chasing John. 0.9162907318741551

The dog 0.5108256237659907

the rocky 0.5108256237659907

rocky brook. 0.5108256237659907

little bear 0.5108256237659907

The little 0.5108256237659907

in the 0.22314355131420976


Draw Map-Reduce Diagram for the TF-IDF and W2V (similar to Lab2)

![](https://github.com/ROHITHKUMARN/CS5560-Rohithkumar-N-Lab/blob/master/LabAssignments/Lab%20Assignment3/Documentation/tfidfmr.jpeg)

![](https://github.com/ROHITHKUMARN/CS5560-Rohithkumar-N-Lab/blob/master/LabAssignments/Lab%20Assignment3/Documentation/w2vmr.jpeg)

### 2.In Class Question

Write a simple spark program to read a dataset and find the W2V Synonyms for the Top TF-IDF Words

a.Try without NLP

![](https://github.com/ROHITHKUMARN/CS5560-Rohithkumar-N-Lab/blob/master/LabAssignments/Lab%20Assignment3/Documentation/w2vot.png)

Synonyms for : Tims  Wagner

he 8.89856837528075E-4
spokesperson. 8.748549087219365E-4

b.Try with Lemmatization

![](https://github.com/ROHITHKUMARN/CS5560-Rohithkumar-N-Lab/blob/master/LabAssignments/Lab%20Assignment3/Documentation/w2vlemma.png)

Synonyms for : final

complete 7.774120465481395E-4

end 7.401676544272775E-4

c.Try with NGramsCompare the results from (a), (b) and (c) 

![](https://github.com/ROHITHKUMARN/CS5560-Rohithkumar-N-Lab/blob/master/LabAssignments/Lab%20Assignment3/Documentation/w2vngram.png)

Synonyms for : the dog

start chase 9.915013633335034E-4
dog saw 9.78264795404179E-4

### 3.Take home Question

Create a simple question answering system as an extension of the dataset and tasks done in (2). 
Continuation from Tutorial 

2. Question Answering system should be able to enrich the questions and answers based TF-IDF, W2V and N-Gram approaches. Use the diagram to guide you.

![](https://github.com/ROHITHKUMARN/CS5560-Rohithkumar-N-Lab/blob/master/LabAssignments/Lab%20Assignment3/Documentation/QA.png)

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

