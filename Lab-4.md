# Lab 4 

### Assignment:
1.In Class Question: 
Write a simple spark program to read a dataset and do the following tasks

a.Extract Triplets using OpenIE

Sample Output:
  
  Walking,leads to,longer life,0.6164236574361208:  more,are,longer benefits walking,0.9928316568949014  :

  yoga,includes,breath control,1.0  :

  yoga,originated in,India,1.0  :

  beginner,poses in,yoga,1.0  :

  bridge pose,can cause,neck sprain,1.0  :

  bridge pose,is good for,digestion,1.0:  bridge pose,is,good,1.0  :

  cat,pose,good for spine,1.0:  cat,pose,good,1.0  :

  :
  :
  spine,relieves,stress,1.0  :
  :
  fish,pose,cures constipation,1.0  :

  :

  gate pose,stretching,torso,1.0:  gate pose,is,good,1.0  :

  your toes,balancing,yourself,1.0:  yoga,pose for,stress,1.0:  yoga pose,is squat,can done,1.0  :

  yoga pose,is,pose,1.0:  your legs,supporting,it,1.0:  yoga,pose for,kids,1.0  :

  yoga,pose for,people,1.0:  yoga pose,is,tree pose,1.0:  yoga,pose for,older people,1.0  :

  tree pose,is,good,1.0:  tree pose,is good for,leg,1.0  :

  mountain pose,prevents,older people,1.0:  mountain pose,prevents,people,1.0  :

  cat,pose,good for lower pain,1.0:  cat,pose,good for lower back pain,1.0:  cat,pose,good for pain,1.0:  

  cat,pose,good,1.0:  cat,pose,good for back pain,1.0  

  shoulder rolls,is,good,1.0:  shoulder rolls,is good for,neck pain,1.0  :

  toe,pose,good,1.0:  big toe,pose,good,1.0  :

  exercise,improves,symptoms,1.0:  aerobic exercise,improves,symptoms,1.0:  aerobic exercise,improves,symptoms of depression,1.0:  exercise,improves,symptoms of depression,1.0  :

  your cholesterol,reduce,your risk of type 2 diabetes,1.0:  your cholesterol,improve,your function,1.0:  your cholesterol,improve,your immune function,1.0:  your cholesterol,reduce,your risk,1.0  :

  you,shed,weight,1.0:  you,shed,excess weight,1.0  :

  warrior,pose,good,1.0  :

  :

  :

  bridge pose,is good for,heart,1.0:  bridge pose,is,good,1.0  :

  pose,are,good,1.0:  pose,are good for,lungs,1.0  :

  :

b.Extract Semantic Meaning using ConceptNet

[[tire]] is part of [[a car]].

[[wheel]] is part of [[car]].

[[tire]] is part of [[a car]].

[[a radiator]] is part of [[a car]]

[[wheel]] is part of [[car]].

[[door]] is part of [[car]].

[[A bumper]] is part of [[a car]]

[[An engine ]] is part of [[a car ]]

[[A horn]] is part of [[a car]]

[[steering wheel]] is part of [[car]].

c.Extract Synonyms using WordNet


Finding parts of speech for car.
n


Definitions for car:
(postpositive) vehicle

4WD
Model T
S.U.V.
SUV
Stanley Steamer
ambulance
amphibian
amphibious vehicle
auto
automobile

d.Group the Data into LDA in below given pipeline and compare results

i.Data=>LDA

Corpus summary:
	 Training set size: 417 documents
	 Vocabulary size: 1217 terms
	 Training set size: 3240 tokens
	 Preprocessing time: 2.485492548 sec
Finished training LDA model.  Summary:
	 Training time: 10.205687116 sec
	 Training data average log likelihood: -34.34147758111222

20 topics:

![](https://github.com/ROHITHKUMARN/CS5560-Rohithkumar-N-Lab/blob/master/LabAssignments/Lab%20Assignment4/Documentation/data_lda.png)

ii.Data=> NLP =>LDA

Corpus summary:
	 Training set size: 417 documents
	 Vocabulary size: 935 terms
	 Training set size: 3584 tokens
	 Preprocessing time: 6.170202962 sec
Finished training LDA model.  Summary:
	 Training time: 8.784446851 sec
	 Training data average log likelihood: -31.725881792584097

![](https://github.com/ROHITHKUMARN/CS5560-Rohithkumar-N-Lab/blob/master/LabAssignments/Lab%20Assignment4/Documentation/data_NLP_LDA.png)

iii.Data=>NLP=>StopWord=>LDA

Corpus summary:
	 Training set size: 417 documents
	 Vocabulary size: 744 terms
	 Training set size: 2172 tokens
	 Preprocessing time: 6.39226488 sec
Finished training LDA model.  Summary:
	 Training time: 7.672382203 sec
	 Training data average log likelihood: -18.95561316901192

20 topics:

![](https://github.com/ROHITHKUMARN/CS5560-Rohithkumar-N-Lab/blob/master/LabAssignments/Lab%20Assignment4/Documentation/data_NLP_SP_LDA.png)

iv.Data=>NLP=>StopWord=>TFIDF=>LDA

Corpus summary:
	 Training set size: 417 documents
	 Vocabulary size: 744 terms
	 Training set size: 2172 tokens
	 Preprocessing time: 6.386345682 sec
Finished training LDA model.  Summary:
	 Training time: 8.839035212 sec
	 Training data average log likelihood: -70.94211742116258

20 topics:

![](https://github.com/ROHITHKUMARN/CS5560-Rohithkumar-N-Lab/blob/master/LabAssignments/Lab%20Assignment4/Documentation/data_nlp_sp_tfidf.png)

Report your insights on each of the task.

## 2.Take home Question
Create a simple question answering system as an extension of the dataset and tasks done in
 
(1).Continuation from Tutorial

 a.Use OpenIE for triplet extraction

 b.Use ConceptNet to enhance the semantic meaning of entities

 c.Use WordNet and LDA to enhance the answers and reformulate or group questionsQuestion

Answering system should be able to enrich the questions and answers based OpenIE, WordNet and LDA approaches. Use the diagram to guide you.

d.
Use the Question Type(https://en.wikipedia.org/wiki/Interrogative_word).

Suggestions are When, Who, What. Also try your questions with Google Search engine (https://google.com) 

or the Yahoo AnswerDemo (https://answers.yahoo.com/). See additional details based Tutorial 4PPTe.Q&A System

## Output:

### sample Output1:

### <Triplets>-----><Subject, Predicate, Object> talking about exercises:

  Running,are examples of,cardio exercises,1.0

  Running,are,examples,1.0  

  exercise,are,different types,1.0

  Aerobic exercise,are,different types,1.0

  exercise,are types of,exercises,1.0

  exercise,are,types,1.0

  Aerobic exercise,are different types of,exercises,1.0

  exercise,are different types of,exercises,1.0

  Aerobic exercise,are,types,1.0

  Aerobic exercise,are types of,exercises,1.0  

  Leg Lifts,are,exercises,1.0

  people,suffering from,pain,0.459857119498159

  Leg Lifts,are exercises for,people suffering,1.0

  Leg Lifts,are bad exercises for,people suffering from back pain,1.0

  Leg Lifts,are exercises for,people,1.0

  Leg Lifts,are exercises for,people suffering from back pain,1.0

  Leg Lifts,are bad exercises for,people suffering from pain,1.0

  Leg Lifts,are bad exercises for,people,1.0

  Leg Lifts,are,bad exercises,1.0

  Leg Lifts,are exercises for,people suffering from pain,1.0

  people,suffering from,back pain,0.459857119498159

  Leg Lifts,are bad exercises for,people suffering,1.0  

  exercise,improves,symptoms,1.0

  aerobic exercise,improves,symptoms,1.0

  aerobic exercise,improves,symptoms of depression,1.0

  exercise,improves,symptoms of depression,1.0  

  you,must provide,your body,1.0  

  Cardiovascular exercise,is,essential,1.0  

  Inspire others,are benefits of,gym exercises,0.5855353624537981

  Inspire others,are,benefits,0.5855353624537981 

![](https://github.com/ROHITHKUMARN/CS5560-Rohithkumar-N-Lab/blob/master/LabAssignments/Lab%20Assignment4/Documentation/s1.png)

### Welcome to question answering system

Please enter your question,Enter Bye to Quit

Elliptical machine

Triplet related to Elliptical and machine

  Machine,used,Stationary Bike.,1.0

  Elliptical Machine,used,Legs,1.0

  Machine,are used at,gym for thighs,1.0

  Elliptical Machine,used,Tone Your Thighs,1.0

  Machine,used,Legs,1.0

  Machine,are used at,gym,1.0

  Elliptical Machine,are used at,gym,1.0

  Elliptical Machine,are used at,gym for thighs,1.0

  Machine,are used at,gym for thinner thighs,1.0

  Elliptical Machine,are used at,gym for thinner thighs,1.0

  Elliptical Machine,used,Treadmill,1.0

  Elliptical Machine,are,used,1.0

  Machine,used,Tone Your Thighs,1.0

  Elliptical Machine,used,Stationary Bike.,1.0

  Machine,are,used,1.0

  Machine,used,Treadmill,1.0  

![](https://github.com/ROHITHKUMARN/CS5560-Rohithkumar-N-Lab/blob/master/LabAssignments/Lab%20Assignment4/Documentation/s2.png)