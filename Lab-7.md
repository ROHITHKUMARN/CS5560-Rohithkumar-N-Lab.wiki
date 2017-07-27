Lab 7 Assignment:

1. In Class Questions

Generate a knowledge graph (ontology learning) as explained in tutorial in the following manner.

 i. Create  a class hierarchy (classes) for a given domain (e.g., Food, Family) containing at
least 5 classes

![](https://github.com/ROHITHKUMARN/CS5560-Rohithkumar-N-Lab/blob/master/LabAssignments/Lab%20Assignment7/Documentation/classes.png)


ii. Create properties by specifying domains (subjects) and ranges (objects) (at least 5 properties)

![](https://github.com/ROHITHKUMARN/CS5560-Rohithkumar-N-Lab/blob/master/LabAssignments/Lab%20Assignment7/Documentation/Props.png)

iii. Prepare a paragraph (in the same domain with your ontology) containing at least 5 sentences (containing at least 10 instances)

   ![](https://github.com/ROHITHKUMARN/CS5560-Rohithkumar-N-Lab/blob/master/LabAssignments/Lab%20Assignment7/Documentation/Individuals.png)
                        

iv. Generate a knowledge graph including new Individuals and new Triplets by the execution of the knowledge graph generation program.

![](https://github.com/ROHITHKUMARN/CS5560-Rohithkumar-N-Lab/blob/master/LabAssignments/Lab%20Assignment7/Documentation/Owlfile.png)

v. Design at least 5 questions and  execute the DL queries with your new knowledge graph

![](https://github.com/ROHITHKUMARN/CS5560-Rohithkumar-N-Lab/blob/master/LabAssignments/Lab%20Assignment7/Documentation/q1.png)

![](https://github.com/ROHITHKUMARN/CS5560-Rohithkumar-N-Lab/blob/master/LabAssignments/Lab%20Assignment7/Documentation/q2.png)

![](https://github.com/ROHITHKUMARN/CS5560-Rohithkumar-N-Lab/blob/master/LabAssignments/Lab%20Assignment7/Documentation/q3.png)

![](https://github.com/ROHITHKUMARN/CS5560-Rohithkumar-N-Lab/blob/master/LabAssignments/Lab%20Assignment7/Documentation/q4.png)

![](https://github.com/ROHITHKUMARN/CS5560-Rohithkumar-N-Lab/blob/master/LabAssignments/Lab%20Assignment7/Documentation/q6.png)

i. Visualize ontologies and report about your results/observations from the steps 1-5

2. Take Home Question

i. Design your own ontology (classes, hierarchy, object and data properties) based on two datasets from the following datasets

a. Your own data

b. Stanford data https://rajpurkar.github.io/SQuAD-explorer/

c. Yahoo! Answer data (The training data contains 2,698 questions, already labeled with one of the following 7 categories. The test data contains 1,874 questions that are unlabeled). 

ii. Automatically create a set of individuals and  triplets from your dataset based on classes and properties in your ontology 

### Sample Triplets:

EM1-like immunoreactivity,relatedTo,diffused,Data

notable staining,relatedTo,cup,Data

fibers,relatedTo,inst,Data

Perikarya,relatedTo,UT,Data

immunoreactive fibers,relatedTo,immediate,Data

receptors,relatedTo,saturated,Data

Perikarya,relatedTo,adult,Data

pattern,relatedTo,Laffer,Data

overall pattern,relatedTo,announce,Data

Perikarya,relatedTo,allow,Data

mu,relatedTo,F,Data

pattern,relatedTo,Florida,Data

immunoreactive fibers,relatedTo,latter-day,Data

mu,relatedTo,I,Data

Perikarya,relatedTo,ampulla,Data

mouse,relatedTo,control,Data

overall pattern,relatedTo,Chinchilla,Data

mouse,relatedTo,ascertained,Data

pattern,relatedTo,Christmas,Data

receptors,relatedTo,reportable,Data

Perikarya,relatedTo,abdomen,Data

overall pattern,relatedTo,Hydrochoerus,Data

overall pattern,relatedTo,interchangeable,Data

pattern,relatedTo,Goth,Data

Perikarya,relatedTo,allot,Data

fibers,relatedTo,aorist,Data

fibers,relatedTo,aid,Data

immunoreactivity,relatedTo,divided,Data

pattern,relatedTo,EKG,Data

receptors,relatedTo,notifiable,Data

EM2,relatedTo,resolute,Data


iii. Formulate at least 10 valid and informative queries, implement them using DL queries, and execute them by mapping questions to DL queries. Report the results

### Ontology:

![](https://github.com/ROHITHKUMARN/CS5560-Rohithkumar-N-Lab/blob/master/LabAssignments/Lab%20Assignment7/Documentation/Screen%20Shot%202017-07-26%20at%209.41.26%20AM.png)

## Queries:

![](https://github.com/ROHITHKUMARN/CS5560-Rohithkumar-N-Lab/blob/master/LabAssignments/Lab%20Assignment7/Documentation/Screen%20Shot%202017-07-27%20at%2012.39.03%20AM.png)

![](https://github.com/ROHITHKUMARN/CS5560-Rohithkumar-N-Lab/blob/master/LabAssignments/Lab%20Assignment7/Documentation/Screen%20Shot%202017-07-26%20at%2011.02.14%20AM.png)

![](https://github.com/ROHITHKUMARN/CS5560-Rohithkumar-N-Lab/blob/master/LabAssignments/Lab%20Assignment7/Documentation/Screen%20Shot%202017-07-26%20at%2011.04.20%20AM.png)

![](https://github.com/ROHITHKUMARN/CS5560-Rohithkumar-N-Lab/blob/master/LabAssignments/Lab%20Assignment7/Documentation/Screen%20Shot%202017-07-26%20at%2011.05.21%20AM.png)

![](https://github.com/ROHITHKUMARN/CS5560-Rohithkumar-N-Lab/blob/master/LabAssignments/Lab%20Assignment7/Documentation/Screen%20Shot%202017-07-26%20at%2011.12.13%20AM.png)

![](https://github.com/ROHITHKUMARN/CS5560-Rohithkumar-N-Lab/blob/master/LabAssignments/Lab%20Assignment7/Documentation/Screen%20Shot%202017-07-26%20at%2011.13.51%20AM.png)

![](https://github.com/ROHITHKUMARN/CS5560-Rohithkumar-N-Lab/blob/master/LabAssignments/Lab%20Assignment7/Documentation/Screen%20Shot%202017-07-26%20at%2011.22.47%20AM.png)

iv. Conduct Machine Learning Tasks with the Yahoo Questions/Answers datasets at https://umkc.box.com/s/4cvpv05cxets8jb2t5qf5vqvwoyrgxe3 (at least 3 categories)

Cluster 1:

(Obesity,Obesity,Causes,LungNeutrophilia)
(Obesity,Obesity,IsAssociatedWith,IncreasedSeverity)
(LinkObesity,LinkObesity,IsWith,IncreasedPrevalenceOfSinonasalDisease)
(Obesity,Obesity,IsAssociatedWith,IncreasedSeverityOfSinonasalDisease)
(Obesity,Obesity,Is,Associated)
(Obesity,Obesity,IsAssociatedWith,SeverityOfDisease)
(Obesity,Obesity,IsAssociatedWith,SeverityOfSinonasalDisease)
(Obesity,Obesity,IsAssociatedWith,Severity)
(Obesity,Obesity,IsAssociatedWith,IncreasedSeverityOfDisease)

LDA for Cluster 1:

Corpus summary:
	 Training set size: 9 documents
	 Vocabulary size: 9 terms
	 Training set size: 9 tokens
	 Preprocessing time: 2.080509817 sec

Finished training LDA model.  Summary:
	 Training time: 5.198405522 sec
	 Training data average log likelihood: -1.9418316856741944

1 topics:
TOPIC_0;(Obesity,Obesity,Is,Associated);0.25491136480050636
TOPIC_0;(Obesity,Obesity,IsAssociatedWith,IncreasedSeverityOfDisease);0.22329619487014404
TOPIC_0;(Obesity,Obesity,IsAssociatedWith,SeverityOfDisease);0.22329619487014404
TOPIC_0;(Obesity,Obesity,IsAssociatedWith,IncreasedSeverity);0.14924812272960278
TOPIC_0;(Obesity,Obesity,IsAssociatedWith,IncreasedSeverityOfSinonasalDisease);0.14924812272960278

Visualize ontologies and report your results and observations on  (i), (ii), (iii), (iv) questions

Cluster 2:

(SinonasalDisease,SinonasalDisease,CanContributeTo,AsthmaControl)
(DiagnosticCriteria,DiagnosticCriteria,Should,ShouldDescriptive)
(Disease,Disease,CanContributeTo,PoorAsthmaControl)
(Disease,Disease,CanContributeTo,AsthmaControl)
(SinonasalDiseaseSymptoms,SinonasalDiseaseSymptoms,IsWith,IncreasedAsthmaSeverity)
(SinonasalDisease,SinonasalDisease,CanContributeTo,PoorAsthmaControl)
(DiagnosticCriteria,DiagnosticCriteria,Avoid,AttributionOfCausality)

LDA for Cluster 2:

Corpus summary:
	 Training set size: 7 documents
	 Vocabulary size: 7 terms
	 Training set size: 7 tokens
	 Preprocessing time: 1.927726375 sec

Finished training LDA model.  Summary:
	 Training time: 4.972805106 sec
	 Training data average log likelihood: -1.3718999933010225

1 topics:
TOPIC_0;(SinonasalDiseaseSymptoms,SinonasalDiseaseSymptoms,IsWith,IncreasedAsthmaSeverity);0.3051858709562413
TOPIC_0;(DiagnosticCriteria,DiagnosticCriteria,Should,ShouldDescriptive);0.28789963443543704
TOPIC_0;(SinonasalDisease,SinonasalDisease,CanContributeTo,PoorAsthmaControl);0.20345724730416084
TOPIC_0;(DiagnosticCriteria,DiagnosticCriteria,Avoid,AttributionOfCausality);0.20345724730416084


### Stanford dataset
![](https://github.com/ROHITHKUMARN/CS5560-Rohithkumar-N-Lab/blob/master/LabAssignments/Lab%20Assignment7/Documentation/sport.png)


