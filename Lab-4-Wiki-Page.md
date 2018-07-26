1.0 Objective

The objective for the lab was to stream data from twitter and count the number of words in a tweet.

2.0 Approach


The first part is to sign up as a developer for twitter. You will need to do this to get a Consumer Key, Consumer Secret, Access Token, and Access Secret which will allow you to stream tweets.

Next, there are two different codes that will be developed. The first one sets up a socket to stream data and the second one takes the data stream and counts the number of words in a tweet. To set up the socket the python socket library is used and python 2.7 was used. Problems can occur when using python 3. To create a socket and specify the host and port the following code was used:

s = socket.socket()
s.bind(host, port)

The listen() command is used to connect to the client server. Once the connection is made the accept() command is used to receive the data from the client server.

For the word count portion, spark was used. First, the SparkContext() needs to be setup followed by the socketTextStream(). For the text stream to work the port and host must match the socket code. The data stream will be in unicode that will need to be converted to a dictionary. Once the data is in a dictionary the text portion can be extracted by using the following code:

text = tweetdict["text"]

From there the standard Spark MapReduce word count code was used.


3.0 Full Source Code


Streaming Code
![](https://github.com/plfoley10/UMKC-CSEE-5590---Big-Data-Programming-Labs/blob/master/Lab4/Documentation/Part2A1.JPG)
![](https://github.com/plfoley10/UMKC-CSEE-5590---Big-Data-Programming-Labs/blob/master/Lab4/Documentation/Part2A2.JPG)
![](https://github.com/plfoley10/UMKC-CSEE-5590---Big-Data-Programming-Labs/blob/master/Lab4/Documentation/Part2A3.JPG)


Word Count Code
![](https://github.com/plfoley10/UMKC-CSEE-5590---Big-Data-Programming-Labs/blob/master/Lab4/Documentation/Part2B.JPG)

5.0 Evaluation

The final output is the following:


![](https://github.com/plfoley10/UMKC-CSEE-5590---Big-Data-Programming-Labs/blob/master/Lab4/Documentation/Output.JPG)
