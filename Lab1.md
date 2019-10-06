## Student ID : 24 : Madhuri Sarode
## Student ID : 4 : Bhargavi
## Student ID : 16 : Bhavana

HadoopMapReduce Algorithm

Purpose and Plan
1 . To understand and effectively implement map reduce functionality for use cases such as finding common facebook friends and extracting required results from youtube dataset.
2. Hive - Store the input data from kaggle into tables using hive commands using complex data types and execute 
           various queries on the dataset.
   Solr - Upload the document into Solr and explore many ways of querying the data.


***

# 1)Mapreduce functionality applied to find Facebook common friends.

**`Problem Statement`** : Facebook  has  a  list  of  friends. When a person visits someone's profile, there may be a list of friends that person has in common with the profile being visited. Our goal is to find this list of common friends between two people. MapReduce can be used, so that everyone's common friends can be calculated once a day and those results can be stored for quick lookup.


### Algorithm
 
The Map reduce diagram is as follows for the problem statement
![](https://github.com/MadhuriSarode/BDP/blob/master/Lab_1/Q1Screenshots/MapReduceDiagram.png)

1)The input from the data is listed for each friends (ex: A->B,C,D). This input is extracted and node to node connection is shown in the input data file such (AB,AC,AD)
2)The mapper reads this from the text data file row by row and input is split in the splitter phase.
3)The node to node connection list is sent from mapper to reducer as (AB,AC,AD..etc). This is the key and this information is added into a Hashmap where for each node, the list of connected nodes are added into the hash map
HashMap<String,List<ArrayString>>.
ex:A->B,C,D
   B->A,C,D,E
   C->A,D,C,E
       .
       .

4)In the reduce phase, each node along with every other node is checked to find common nodes between them, using a util retainall function on HashSet
ex:A->B,C,D
   B->A,C,D,E     = (A,B) = (C,D)
       .                  .
       .                  .

5)This list of common friends between each node is shuffled and sorted and pushed to context, from where it is written to output file.




The MapReduce java program [CommonFriends.java](https://github.com/MadhuriSarode/BDP/blob/master/Lab_1/Source_Code/CommonFriends.java) is as follows.
![](https://github.com/MadhuriSarode/BDP/blob/master/Lab_1/Q1Screenshots/a1.png)

The input file [Friends.txt](https://github.com/MadhuriSarode/BDP/blob/master/Lab_1/Input_Sample_Data/Friends.txt) is pushed into HDFS using following commands
![](https://github.com/MadhuriSarode/BDP/blob/master/Lab_1/Q1Screenshots/a2.png)

The Maven clean install is performed in the project directory. After the successful install, the jar file is created in the target directory
![](https://github.com/MadhuriSarode/BDP/blob/master/Lab_1/Q1Screenshots/a3.png)
![](https://github.com/MadhuriSarode/BDP/blob/master/Lab_1/Q1Screenshots/a4.png)

This jar file executable is run on the input file to get the output.
The format of the command is as follows
hadoop jar 'jarfile name along with location' 'Classname to run' 'inputfilepath' 'outputfilepath'
![](https://github.com/MadhuriSarode/BDP/blob/master/Lab_1/Q1Screenshots/a5.png)
![](https://github.com/MadhuriSarode/BDP/blob/master/Lab_1/Q1Screenshots/a6.png)
The output directory can be seen in HDFS file system.
For each pair of friends, common friends are listed. [Output.txt](https://github.com/MadhuriSarode/BDP/blob/master/Lab_1/Output_Data/CommonFriends.txt)
![](https://github.com/MadhuriSarode/BDP/blob/master/Lab_1/Q1Screenshots/a7.png)


***

# 2) Map reduce functionality applied to analyze youtube dataset

The java code [YoutubeVideos.java](https://github.com/MadhuriSarode/BDP/blob/master/Lab_1/Source_Code/YouTubeVideos.java) and the below image shows the code for finding out what are the top 5 categories with maximum number of videos uploaded.
![](https://github.com/MadhuriSarode/BDP/blob/master/Lab_1/Q2Screenshots/a1.png)

The Maven clean install is performed in the project directory. After the successful install, the jar file is created in the target directory
![](https://github.com/MadhuriSarode/BDP/blob/master/Lab_1/Q2Screenshots/a2.png)
![](https://github.com/MadhuriSarode/BDP/blob/master/Lab_1/Q2Screenshots/a3.png)

This jar file executable is run on the input file to get the output.
The format of the command is as follows
hadoop jar 'jarfile name along with location' 'Classname to run' 'inputfilepath' 'outputfilepath'
![](https://github.com/MadhuriSarode/BDP/blob/master/Lab_1/Q2Screenshots/a4.png)
![](https://github.com/MadhuriSarode/BDP/blob/master/Lab_1/Q2Screenshots/a5.png)

The input data file [Sample_Youtube_DataSet.txt](https://github.com/MadhuriSarode/BDP/blob/master/Lab_1/Input_Sample_Data/Sample_Youtube_Dataset.txt) is as follows.The data file has been cleaned. Few columns which were too large and of no use such as related video IDs are removed. The file columns are re-arranged as video ID, category , rating and so on..
![](https://github.com/MadhuriSarode/BDP/blob/master/Lab_1/Q2Screenshots/a6.png)

The output file HDFS is generated after the jar file has been run with input file. Shows the count of all the categories and their count 
![](https://github.com/MadhuriSarode/BDP/blob/master/Lab_1/Q2Screenshots/a7.png)

The data from the output file is taken and sort command is applied on it and first 5 records are printed.This shows the required [output](https://github.com/MadhuriSarode/BDP/blob/master/Lab_1/Output_Data/YoutubeTop5Categories.txt) for the question
![](https://github.com/MadhuriSarode/BDP/blob/master/Lab_1/Q2Screenshots/a8.png)

The java file for finding out the top 10 rated videos on youtube is as follows. [YoutubeVideosRatings.java](https://github.com/MadhuriSarode/BDP/blob/master/Lab_1/Source_Code/YouTubeVideos.java).
The jar is run after maven installation.
![](https://github.com/MadhuriSarode/BDP/blob/master/Lab_1/Q2Screenshots/a9.png)
![](https://github.com/MadhuriSarode/BDP/blob/master/Lab_1/Q2Screenshots/a10.png)

The output HDFS file shows all the aggregate ratings for all the videos in the file. 
![](https://github.com/MadhuriSarode/BDP/blob/master/Lab_1/Q2Screenshots/a11.png)

The output is sorted and top 10 is printed as follows.  [YouTubeTop10Ratings](https://github.com/MadhuriSarode/BDP/blob/master/Lab_1/Output_Data/YoutubeTop10Ratings.txt)
![](https://github.com/MadhuriSarode/BDP/blob/master/Lab_1/Q2Screenshots/a12.png)


***

# 3)Dataset analysis using Hive and Solr


## Hive
We login to Hive and create database, under which tables can be created.
Use database command is used to specify hive to use the database name specified.
![](https://github.com/MadhuriSarode/BDP/blob/master/Lab_1/Q3ScrenShots/a1.png)

Create table zomato with all the columns from the input data file. The complex data types struct is used for Cuisines, array string for locality and map of string, string for currency. The usage and querying of the data from these complex data fields are shown below.
The delimiter '$' in the last row of table creation says, the collections such as arrays, struct are separated by $. And maps keys terminated by ':' says, the map key value pairs are separated.
![](https://github.com/MadhuriSarode/BDP/blob/master/Lab_1/Q3ScrenShots/a2.png)
![](https://github.com/MadhuriSarode/BDP/blob/master/Lab_1/Q3ScrenShots/a3.png)

The data file is loaded onto the table
![](https://github.com/MadhuriSarode/BDP/blob/master/Lab_1/Q3ScrenShots/a4.png)

The input zomato.csv file is as follows.
![](https://github.com/MadhuriSarode/BDP/blob/master/Lab_1/Q3ScrenShots/a5.png)


After the data has been loaded onto the table, the following queries can be applied 
### Query1:
![](https://github.com/MadhuriSarode/BDP/blob/master/Lab_1/Q3ScrenShots/hq1.png)
### Query2:
![](https://github.com/MadhuriSarode/BDP/blob/master/Lab_1/Q3ScrenShots/hq2.png)
### Query3:
![](https://github.com/MadhuriSarode/BDP/blob/master/Lab_1/Q3ScrenShots/hq3.png)
### Query4:
![](https://github.com/MadhuriSarode/BDP/blob/master/Lab_1/Q3ScrenShots/hq4.png)
### Query5:
![](https://github.com/MadhuriSarode/BDP/blob/master/Lab_1/Q3ScrenShots/hq5.png)
### Query6:
![](https://github.com/MadhuriSarode/BDP/blob/master/Lab_1/Q3ScrenShots/hq6a.png)
![](https://github.com/MadhuriSarode/BDP/blob/master/Lab_1/Q3ScrenShots/hq6b.png)
### Query7:
![](https://github.com/MadhuriSarode/BDP/blob/master/Lab_1/Q3ScrenShots/hq7.png)
### Query8:
![](https://github.com/MadhuriSarode/BDP/blob/master/Lab_1/Q3ScrenShots/hq8.png)
### Query9:
![](https://github.com/MadhuriSarode/BDP/blob/master/Lab_1/Q3ScrenShots/hq9a.png)
![](https://github.com/MadhuriSarode/BDP/blob/master/Lab_1/Q3ScrenShots/hq9b.png)
### Query10:
![](https://github.com/MadhuriSarode/BDP/blob/master/Lab_1/Q3ScrenShots/hq10.png)
### Query11:
![](https://github.com/MadhuriSarode/BDP/blob/master/Lab_1/Q3ScrenShots/hq11.png)
### Query12:
![](https://github.com/MadhuriSarode/BDP/blob/master/Lab_1/Q3ScrenShots/hq12.png)



***


## Solr

The document using Solr for indexing and then queried.

The Solr new instance directory is created, and a collection named zomato is created.
In that collection we upload a document which is indexed by Solr Lucene.
![](https://github.com/MadhuriSarode/BDP/blob/master/Lab_1/Q3ScrenShots/s1.png)
The Schema.xml shows the various column ids and the unique Ids that the document contains.
![](https://github.com/MadhuriSarode/BDP/blob/master/Lab_1/Q3ScrenShots/s2.png)
The data is updated using update request handler.
![](https://github.com/MadhuriSarode/BDP/blob/master/Lab_1/Q3ScrenShots/s3a.png)
Once the document column ids and the schema.xml file are compatible, the data gets uploaded and indexed. The success message shows this.
![](https://github.com/MadhuriSarode/BDP/blob/master/Lab_1/Q3ScrenShots/s3b.png)


The following are the queries executed using select request handler in the query window.

### Query 1:
![](https://github.com/MadhuriSarode/BDP/blob/master/Lab_1/Q3ScrenShots/sq1.png)
### Query 2:
![](https://github.com/MadhuriSarode/BDP/blob/master/Lab_1/Q3ScrenShots/sq2.png)
### Query 3:
![](https://github.com/MadhuriSarode/BDP/blob/master/Lab_1/Q3ScrenShots/sq3.png)
### Query 4:
![](https://github.com/MadhuriSarode/BDP/blob/master/Lab_1/Q3ScrenShots/sq4.png)
### Query 5:
![](https://github.com/MadhuriSarode/BDP/blob/master/Lab_1/Q3ScrenShots/sq5.png)
### Query 6:
![](https://github.com/MadhuriSarode/BDP/blob/master/Lab_1/Q3ScrenShots/sq6.png)
### Query 7:
![](https://github.com/MadhuriSarode/BDP/blob/master/Lab_1/Q3ScrenShots/sq7.png)
### Query 8:
![](https://github.com/MadhuriSarode/BDP/blob/master/Lab_1/Q3ScrenShots/sq8.png)
### Query 9:
![](https://github.com/MadhuriSarode/BDP/blob/master/Lab_1/Q3ScrenShots/sq9.png)
### Query 10:
![](https://github.com/MadhuriSarode/BDP/blob/master/Lab_1/Q3ScrenShots/sq10.png)
### Query 11:
![](https://github.com/MadhuriSarode/BDP/blob/master/Lab_1/Q3ScrenShots/sq11.png)
### Query 12:
![](https://github.com/MadhuriSarode/BDP/blob/master/Lab_1/Q3ScrenShots/sq12.png)




# References:

[hive_complex_data_types](https://acadgild.com/blog/hive-complex-data-types-with-examples)

[hive_Beginner](https://acadgild.com/blog/hive-beginners-guide)


# Contributions:
24 : Madhuri Sarode: Question 1 : Resolved mapper code for finding facebook friends, Reducer and combiner part for the usecase of finding the common friends between each friends.
Question 3 : Cleaned zomato data for both solr and hive. (34%)

4 : Chennupati,Bhargavi Saipoojitha : Question2 :Resolved mapper and reducer code for finding the top 5 categories with maximum number of videos uploaded and top 10 rated videos on youtube . (33%)

16 : Bhavana Deepti : Question 3: Uploaded zomato data file onto hive and Solr. Used complex data types in data table creation. Executed 10 queries in both hive and Solr on the data set.(33%)
