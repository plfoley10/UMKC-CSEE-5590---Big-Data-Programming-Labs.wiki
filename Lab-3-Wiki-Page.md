1.0 Objective

The objective for the lab was to create a Spark MapReduce algorithm that determines the mutual friends of two people.

2.0 Approach

The data used was the following:

![](https://github.com/plfoley10/UMKC-CSEE-5590---Big-Data-Programming-Labs/blob/master/Lab3/Part1/Documentation/Data.JPG)

The first number represents the person and the numbers that follow are the friends of that individual.

To determine the mutual friends there are 3 main steps: the mapping step, the shuffling and sorting step, and the reducing step. The mapping step generates different key value pairs. The key value pairs that are generated during this step is similar to the following:

(0,1) 1,2,4

(0,2) 1,2,4

(0,4) 1,2,4

The shuffling and sorting step the keys that are similar are grouped together. During the reducing step the keys that are the same are reduced to a single key and the values are combined. The values that are duplicate values are the only values that are kept.

3.0 Full Source Code

![](https://github.com/plfoley10/UMKC-CSEE-5590---Big-Data-Programming-Labs/blob/master/Lab3/Part1/Documentation/SourceCode.JPG)

5.0 Evaluation

The final output is the following:

![](https://github.com/plfoley10/UMKC-CSEE-5590---Big-Data-Programming-Labs/blob/master/Lab3/Part1/Documentation/Output.JPG)

6.0 Video Link

https://youtu.be/XI_5Ihri_Dk