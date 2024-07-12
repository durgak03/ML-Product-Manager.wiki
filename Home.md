Welcome to the ML-Product-Manager wiki!

Question 3.
Model Evaluation Metrics to compare the baseline metrics and outcomes.
![image](https://github.com/user-attachments/assets/629d1b32-8625-46eb-8b4c-b068307e0f02)

Question 4

![image](https://github.com/user-attachments/assets/51d6cba9-1171-4a71-b599-53256c7f8fb6)

Question 5
Describe the problematic features you identified and explain how you determined they
were problematic. You should identify two problematic features by a horizontal
comparison and 2 by a vertical comparison. Be sure to explain how you identified them.
Screenshots to show how you set up the interface to find them effectively help. Also
describe what you found in the data when you explored how those features are
confusing the model in specific cases.
Horizontal comparision
1st word selection: adult
Horizontal Comparison Feature= adult;
Absolute Horizontal difference= 0.0032
Feature weight= 0.3023
The frequency=2
● Highlighted feature tells us that 2 instances in the bottom left cell contained the word “adult”; by
contrast, 1 in the top right cell, predicted positive but negative, had the word “adult” in them.
● Outcome (Screenshots below): The model is probably getting confused because the feature and
is either preceded or succeeded by negative phrase or words such as “issues” or “embarrassed”
respectively.
![image](https://github.com/user-attachments/assets/6a30ac93-5468-4a3c-98cf-d7ec4d05dd91)
![image](https://github.com/user-attachments/assets/e4c04537-82c8-4cf1-ad34-f212b5fbd224)
![image](https://github.com/user-attachments/assets/592d92b0-d7a4-4356-ace4-673db43b4b2b)

2nd word selection: crystal
Horizontal Comparison Feature= crystal;
Absolute Horizontal difference= 0.002
Feature weight= 0.5298
The frequency=1
● Highlighted feature tells us that 2 instances in the bottom left cell contained the word “crystal”;
by contrast, 0 in the top right cell, predicted positive but negative, had the word “crystal” in
them.
● Outcome (Screenshots below): The model is probably getting confused because the feature and
is either preceded or succeeded by negative phrase or words such as “declines” or “denying”
respectively.
![image](https://github.com/user-attachments/assets/0515aa4c-8dfe-454a-a34e-6c033dee732f)
![image](https://github.com/user-attachments/assets/53eb31db-4492-4cec-873c-afa8880fed28)

vertical comparision
1st word selection: emotional
Horizontal Comparison Feature= emotional;
Absolute Horizontal difference= 0.0045
Feature weight= 0.0415
The frequency=5
● Highlighted feature tells us that 5 instances in the bottom left cell contained the word
“emotional”; by contrast, 3 in the top right cell, predicted positive but negative, had the word
“emotional” in them.
● Outcome (Screenshots below): The model is probably getting confused because the feature and
is either preceded or succeeded by negative phrase or words such as “wrench”or “Salt” or
“emotional” respectively.
![image](https://github.com/user-attachments/assets/9a838824-62ce-4e65-a12c-46191cd422e5)
![image](https://github.com/user-attachments/assets/e0d990c3-c0e2-46e2-b607-44bc9f201b5e)

2nd word selection: loving
Horizontal Comparison Feature= loving;
Absolute Horizontal difference= 0.002
Feature weight= 0.1042
The frequency=1
● Highlighted feature tells us that 1 instance in the bottom left cell contained the word “loving”; by
contrast, 0 in the top right cell, predicted positive but negative, had the word “loving” in them.
● Outcome (Screenshots below): The model is probably getting confused because the feature and
is either preceded or succeeded by negative phrase or words such as “fierce” or “not”
respectively.
![image](https://github.com/user-attachments/assets/d2c41038-44a7-4213-a29f-797536436670)
![image](https://github.com/user-attachments/assets/e0242536-101a-44b8-899a-5003e2b54b3a)

Question 6
Based on what you learned from the error analysis, come up with some ideas for new features
that you think might help the machine learning algorithm overcome the errors you found.
Explain your proposed features and why you think they will solve the problems you
noticed.
Category Problem of unigram Solution (Combination of Bigram+Trigram)
Context
information
Unigrams overlook word order
and context, making them unfit
for tasks requiring
understanding of word
While bigrams or unigrams may not be
effective in isolation due to their limited
context, the combination of bigrams and
trigrams introduces a border context to
sequence. improve the overall understanding
Polysemy and
Homonymy
Often arised
can’t distinguish
Often rise,
can distinguish effectively
Semantic
Limitations
Unigrams treat words
independently, missing out on
semantic relationships crucial
for tasks like sentiment analysis
or topic modeling.
Combining bigrams and trigrams will address
complex dependency upon words such as
idiomatic expressions, multi-word phrases etc
7. 2 tasks to be done:
- Extract the features and then save the new feature table as an ARFF file named
final.arff. —- Provided as attachment
- Record the new performance values (Accuracy and Kappa). — available below
When we did with just bigrams, our accuracy dropped to 0.5951 from 0.7217
(Screenshot below)
![image](https://github.com/user-attachments/assets/7d54dd47-75be-4a71-aac7-cdb334e55dbb)

When we did with did both bigram and trigram, our accuracy increased to 0.8633
(Screenshot below)
![image](https://github.com/user-attachments/assets/3f3b2211-2a1e-4b00-9989-de15978af192)

8. 2 tasks
Test whether the performance difference is statistically significant.
![image](https://github.com/user-attachments/assets/f4f4730f-248a-49a3-be96-b0c9c5672210)

Try to determine (and describe) the kinds of instances on which the two models perform
differently.
There is no much difference between baseline and competing model when it is “RED”
The Kappa value has increased from 0.4434 to 0.7265 and there has been an improvement in
false positive. The number has gone down from 502 to 264.
Only certain can be interpreted from this screen and a “difference matrix interface” might be
useful to analyse further.