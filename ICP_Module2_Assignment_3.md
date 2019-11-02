Student ID : 24 : Madhuri Sarode

# DataFrames & SQL in Scala/Pyspark

***

## Part –1:

***
1.Import the dataset and create data frames directly on import. 
The survey.csv file is the dataset and it is as follows
![](https://github.com/MadhuriSarode/BDP/blob/master/ICP10/ScreenShots/Survey.png)
The dataset is read using spark.read command along with the header and the data from the file whose path is specified is loaded onto the dataframe.
![](https://github.com/MadhuriSarode/BDP/blob/master/ICP10/ScreenShots/File%201.png)
The output is as follows
![](https://github.com/MadhuriSarode/BDP/blob/master/ICP10/ScreenShots/Output/File%201.png)

2.Save data to file.
![](https://github.com/MadhuriSarode/BDP/blob/master/ICP10/ScreenShots/File%202.png)
The output is as follows. The output file is also written in csv format and saved in the location specified.
![](https://github.com/MadhuriSarode/BDP/blob/master/ICP10/ScreenShots/Output/output.png)

3.Check for Duplicate records in the dataset.
![](https://github.com/MadhuriSarode/BDP/blob/master/ICP10/ScreenShots/File%203.png)
The output is as follows
![](https://github.com/MadhuriSarode/BDP/blob/master/ICP10/ScreenShots/Output/File%203.png)
4.Apply Union operation on the dataset and order the output by CountryName alphabetically. 
![](https://github.com/MadhuriSarode/BDP/blob/master/ICP10/ScreenShots/File%204.png)
The output is as follows
![](https://github.com/MadhuriSarode/BDP/blob/master/ICP10/ScreenShots/Output/File%202.png)
5.Use Groupby Query based on treatment.
![](https://github.com/MadhuriSarode/BDP/blob/master/ICP10/ScreenShots/File%205.png)
The output is as follows
![](https://github.com/MadhuriSarode/BDP/blob/master/ICP10/ScreenShots/Output/File5a.png)
## Part – 2:

***
1.Apply the basic queries related to Joins and aggregate functions (at least 2)
![](https://github.com/MadhuriSarode/BDP/blob/master/ICP10/ScreenShots/File%206.png)
![](https://github.com/MadhuriSarode/BDP/blob/master/ICP10/ScreenShots/Output/File5b.png)
The output is as follows
![](https://github.com/MadhuriSarode/BDP/blob/master/ICP10/ScreenShots/Output/File%206.png)
2.Write a query to fetch 13th Row in the dataset. 
![](https://github.com/MadhuriSarode/BDP/blob/master/ICP10/ScreenShots/File%207.png)
The output is as follows
![](https://github.com/MadhuriSarode/BDP/blob/master/ICP10/ScreenShots/Output/File%207.png)
## Part –3:(bonus)
1.Write a parseLine method to split the comma-delimited row and create a Data frame.
![](https://github.com/MadhuriSarode/BDP/blob/master/ICP10/ScreenShots/File%208.png)
The output is as follows
![](https://github.com/MadhuriSarode/BDP/blob/master/ICP10/ScreenShots/Output/File%208.png)

