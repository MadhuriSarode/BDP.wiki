###  Student ID : 24 : Madhuri Sarode
###  Student ID : 4 : Bhargavi
###  Student ID : 16 : Bhavana

# Hadoop and SQL Transfer Tool -Sqoop

Designed for efficiently transferring bulk data between Hadoop and structured data stores such as relational databases.Sqoop act like ETL tool used to copy data between HDFS and SQL databases.


***
# 1)Sqoop - Import data from RDBMS to HDFS

### mysql : Database creation and data addition
Login to SQL database using the following commands in the cloudera terminal.
The existing and default databases can be used using the command **`show databases;`** 
If needed, new database can be created using the command **`create database database_name;`**
The newly created database can be used for further operations and can be directed to sql using the command 
**`use database_name;`**

![](https://github.com/MadhuriSarode/BDP/blob/master/ICP5/a0.png)

![](https://github.com/MadhuriSarode/BDP/blob/master/ICP5/a1.png)

A table called person is created and 3 records are pushed into the table.

![](https://github.com/MadhuriSarode/BDP/blob/master/ICP5/a2.png)
![](https://github.com/MadhuriSarode/BDP/blob/master/ICP5/a3.png)

The import command is executed to transfer the data from RDBMS to HDFS as follows. Using the command, first sql connection is established, and then sqoop import command tells that the data needs to be imported to HDFS from the table specified in the command.
![](https://github.com/MadhuriSarode/BDP/blob/master/ICP5/a4.png)
![](https://github.com/MadhuriSarode/BDP/blob/master/ICP5/a5.png)

The hadoop file system is checked to confirm the data import using following command
![](https://github.com/MadhuriSarode/BDP/blob/master/ICP5/a6.png)

The data is imported to HDFS file system to a specific target directory using the following command
![](https://github.com/MadhuriSarode/BDP/blob/master/ICP5/a7.png)


The HDFS file system can be checked to confirm the data transfer
![](https://github.com/MadhuriSarode/BDP/blob/master/ICP5/a8.png)


The export tool exports a set of files from HDFS back to an RDBMS. The files given as input to Sqoop contain records, which are called rows in table.
The data in the HDFS file system is exported to the matching table in sql database.
As seen below, the person table is **`truncated`** first and then export command is run to confirm the data export.
![](https://github.com/MadhuriSarode/BDP/blob/master/ICP5/a9.png)
![](https://github.com/MadhuriSarode/BDP/blob/master/ICP5/a10.png)
![](https://github.com/MadhuriSarode/BDP/blob/master/ICP5/a11.png)



***

# 2)Hive - Data import and export between hive and SQL using sqoop

The data tables are created in hive using HQL. Existing hive table called user is used. The data from user table is moved to sql using sqoop export command. The path of the hive table is also specified in the command
![](https://github.com/MadhuriSarode/BDP/blob/master/ICP5/a12.png)
![](https://github.com/MadhuriSarode/BDP/blob/master/ICP5/a13.png)
An empty table is first created in the sql according to the table description of the hive table. And once sqoop export command runs, sql database is queried, we can see that user table is having data.
![](https://github.com/MadhuriSarode/BDP/blob/master/ICP5/a14.png)
![](https://github.com/MadhuriSarode/BDP/blob/master/ICP5/a15.png)



***
# 3)Create Hive Table and export to MySQL  

Empty Stocks table is created in sql database
![](https://github.com/MadhuriSarode/BDP/blob/master/ICP5/a16.png)

Using HQL, hive table is created and data is loaded into it.
![](https://github.com/MadhuriSarode/BDP/blob/master/ICP5/VirtualBox_cloudera-quickstart-vm-5.13.0-0-virtualbox_24_09_2019_01_58_13.png)

Sqoop export command exports data into hive table from sql


![](https://github.com/MadhuriSarode/BDP/blob/master/ICP5/a17.png)
![](https://github.com/MadhuriSarode/BDP/blob/master/ICP5/a18.png)


The stocks table is filled with data from hive table after the export


![](https://github.com/MadhuriSarode/BDP/blob/master/ICP5/a19.png)
![](https://github.com/MadhuriSarode/BDP/blob/master/ICP5/a20.png)


***

# 4) Statistics
![](https://github.com/MadhuriSarode/BDP/blob/master/ICP5/a21.png)

# 5) Word count
![](https://github.com/MadhuriSarode/BDP/blob/master/ICP5/a22.png)
![](https://github.com/MadhuriSarode/BDP/blob/master/ICP5/a23.png)
![](https://github.com/MadhuriSarode/BDP/blob/master/ICP5/a24.png)
![](https://github.com/MadhuriSarode/BDP/blob/master/ICP5/a25.png)
# 6)Identifying pattern
![](https://github.com/MadhuriSarode/BDP/blob/master/ICP5/a26.png)
![](https://github.com/MadhuriSarode/BDP/blob/master/ICP5/a27.png)

