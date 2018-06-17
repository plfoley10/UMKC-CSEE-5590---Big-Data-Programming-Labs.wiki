1.0 Introduction


In this lab, Hadoop MapReduce Algorithm is examined. The algorithm is used to determine the mutual friends of two individuals. 


2.0 Objective


For Lab 1, the objective is to understand the following:


2.1 Implementation of the MapReduce Algorithm to determine the mutual friends of two individuals.


3.0 Input/Output


3.1 Question 1


Build a MapReduce Algorithm that determines the mutual friends of two individuals. In addition, create a MapReduce diagram that shows what happens at each step.


3.1.1 Approach


There are six (6) different steps in the MapReduce Algorithm: input, splitting, mapping, shuffling. reducing, and the final results. Input data for this implementation was entered similar to the following:


A : B C D


A is the person and B, C, and D are the friends of the person. 


The splitting of the data occurred after each line. After the data is split, mapping takes place. During mapping a key/value pair is produced. The following is an example of what is produced during the mapping step:


(A, B) => B C D


(A, B) is the key and B C D are the values. When generating the key, the names will be alphabetical order.


After the key/value pairs are generated for each person during the mapping step, shuffling takes place. During the shuffling the keys that are the same are paired together. The following is an example of the shuffling step:


(A, B) => B C D
(A, B) => A D E


(A, B) are the keys and B C D and A D E are the values.


Once all the keys are paired, reducing takes place. During reducing the final key/values are generated. To do this, any values that are the same for both key/value pairs are kept while any values that are not found in both key/value pairs are discarded. The following is an example of this step:


(A, B) => D


(A, B) is the key and D is the value.


The final step for the MapReduce algorithm is to combine all the key/values into a single output.

3.1.2 Full Source Code


![](https://github.com/plfoley10/UMKC-CSEE-5590---Big-Data-Programming-Labs/blob/master/Lab1/Documentation/SourceCode1.JPG)


![](https://github.com/plfoley10/UMKC-CSEE-5590---Big-Data-Programming-Labs/blob/master/Lab1/Documentation/SourceCode2.JPG)


![](https://github.com/plfoley10/UMKC-CSEE-5590---Big-Data-Programming-Labs/blob/master/Lab1/Documentation/SourceCode3.JPG)


![](https://github.com/plfoley10/UMKC-CSEE-5590---Big-Data-Programming-Labs/blob/master/Lab1/Documentation/Output5.JPG)


4.0 MapReduce Diagram


![](https://github.com/plfoley10/UMKC-CSEE-5590---Big-Data-Programming-Labs/blob/master/Lab1/Documentation/MapreduceDiagram.JPG)


5.0 Evaluation/Conclusion


Overall, the implementation was fairly straightforward. The downside to this code is it can only during mutual friends to someone who is already your friend. However, when using Facebook even if you are not friends with someone you can still determine how many and who are your mutual friends.


7.0 References
https://github.com

