1.0 Objective


The objectives for the lab was to understand how to create a table in Hive, upload data from a database into the Hive table and perform queries on the table.


2.0 Approach


In this lab, Hive was used to query on a database. The database that was chosen was a restaurant database. This database provided the following information:


Restaurant_ID
Restaurant_Name
Country_Code
City
Address
Locality
Locality_Verbose
Longitude
Latitude
Cuisines
Average_Cost_of_two
Currency
Has_Table_booking
Has_Online_delivery
Is_delivering_now
Switch_to_order_menu
Price_range
Aggregate_rating
Rating_color
Rating_text
Votes


To create a table in Hive the following command was used:


create table tablename (column1 data type, column2 data type, ....) specify data format.


In this case since the csv file contained quotes and commas within the quotes the OpenCSVSerde had to be used. This eliminates the quotes from the strings and does not separate the data by the comma found within the quotes.


It is important to keep in mind what data type will be used for each column since that will determine what type of queries can be performed on that column.


After the table was generated the data was uploaded using the command:


load data local inpath '/path/' into table tablename


Once the data was uploaded the data types were altered due to using OpenCSVSerde. Therefore, the data was altered by moving the data into different table.


3.0 Full Source Code


![](https://github.com/plfoley10/UMKC-CSEE-5590---Big-Data-Programming-Labs/blob/master/Lab2/Lab2-Part1/Source/Lab2SoureCode)



5.0 Evaluation


After the table was generate several different queries where performed. The following queries were performed:

1. Show which restaurants had an aggregate rating equal to 4.9.


2. Show which restaurants were a French restaurant.


3. Show which restaurants were located in London.


4. Show which restaurants had more than 20 locations.


5. Show which restaurants were the most expensive.


6. Show which restaurants were located in London and were a French restaurant.


7. Show which restaurants had online booking and online delivery and combine the answers into a array.


8. Show which restaurants were located in the Century City Mall.


9. Show which restaurants had the most votes.


10. Add description to each restaurant depending on their aggregate rating.

6.0 Video Link


[https://youtu.be/gvPftMKaezo](https://youtu.be/gvPftMKaezo)