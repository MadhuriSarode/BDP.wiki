## Student ID 26 : Madhuri Sarode
## Student ID 12 : Chennupati,Bhargavi Saipoojitha
## Student ID Bhavana Deepti

#  Mapreduce Programs


IntelliJ is installed and Source code, sample input files are downloaded into Virtual machine folder.

1. Running the map reduce program to find the word count

The WordCount project is imported into IntelliJ workspace as a maven project
![](https://github.com/MadhuriSarode/BDP/blob/master/ICP2/IntelliJ.png)



The Project is built using maven commands from the working directory

![](https://github.com/MadhuriSarode/BDP/blob/master/ICP2/Terminal_Build_Commands.png)

![](https://github.com/MadhuriSarode/BDP/blob/master/ICP2/Terminal_Build_Success.png)

The input file is placed on HDFS file system in the following location
![](https://github.com/MadhuriSarode/BDP/blob/master/ICP2/Input_File.png)

The jar file after maven install would have been created the in the target directory. Using the hadoop commands, the jar is run to execute the WordCount class.
![](https://github.com/MadhuriSarode/BDP/blob/master/ICP2/Maven_Jar_Run.png)

The Mapreduce job is executed and it can be visualized in the ULR stated during the execution of the job
![](https://github.com/MadhuriSarode/BDP/blob/master/ICP2/Mapreduce_Job_URL.png)

The Output directory is created.
![](https://github.com/MadhuriSarode/BDP/blob/master/ICP2/Output1b.png)

The WordCount is successfully accomplished by the mapreduce job
![](https://github.com/MadhuriSarode/BDP/blob/master/ICP2/Output1a.png)



2. The second program count the only words from the sample text file which starts with 'a'.

The appropriate code changes are as follows
![](https://github.com/MadhuriSarode/BDP/blob/master/ICP2/Question2_Code.png)

The input is in the same path, the sample text file.
Maven build and install is done with the following commands.

maven clean install

Once the new jar is created, it is run using the hadoop command and the following is the output which has a file that only counted and recorded the words starting with 'a'.
![](https://github.com/MadhuriSarode/BDP/blob/master/ICP2/Question2_Code.png)
