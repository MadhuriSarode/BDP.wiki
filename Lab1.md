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





