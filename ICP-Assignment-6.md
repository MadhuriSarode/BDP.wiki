## Student ID : 24 : Madhuri Sarode
## Student ID : 4 : Bhargavi
## Student ID : 16 : Bhavana


***

# Parallel Indexing : Solr and Lucene

A core is a running instance of Lucene along with all of the solr configuration.
The default request handler is select. The result of the data can be obtained in JSON,CSV,XML etc.
The response has a URL which contains the details of the query passed. Looking at the response in an XML structure we can see that it has the following components
    a)Response header- In it if the status is 0, query got executed with no errors. Qtime is the query time. 
                        params are the parameters being passed from the query.
    b)Response - contains the `docs` which has set of fields. Also number of rows/elements/docs found is also 
                  specified at the start with the parameter numFound=x

***
1)Film Dataset

Using the following commands, the solr

![](https://github.com/MadhuriSarode/BDP/blob/master/ICP6/ScrenShots/a1.png)
![](https://github.com/MadhuriSarode/BDP/blob/master/ICP6/ScrenShots/a2.png)
![](https://github.com/MadhuriSarode/BDP/blob/master/ICP6/ScrenShots/a3.png)
![](https://github.com/MadhuriSarode/BDP/blob/master/ICP6/ScrenShots/a4.png)
![](https://github.com/MadhuriSarode/BDP/blob/master/ICP6/ScrenShots/a5.png)
![](https://github.com/MadhuriSarode/BDP/blob/master/ICP6/ScrenShots/a6.png)
![](https://github.com/MadhuriSarode/BDP/blob/master/ICP6/ScrenShots/a7.png)
![](https://github.com/MadhuriSarode/BDP/blob/master/ICP6/ScrenShots/a8.png)
![](https://github.com/MadhuriSarode/BDP/blob/master/ICP6/ScrenShots/a9.png)
![](https://github.com/MadhuriSarode/BDP/blob/master/ICP6/ScrenShots/a10.png)
![](https://github.com/MadhuriSarode/BDP/blob/master/ICP6/ScrenShots/a11.png)
![](https://github.com/MadhuriSarode/BDP/blob/master/ICP6/ScrenShots/a12.png)
![](https://github.com/MadhuriSarode/BDP/blob/master/ICP6/ScrenShots/a13.png)
![](https://github.com/MadhuriSarode/BDP/blob/master/ICP6/ScrenShots/a13.2.png)
![](https://github.com/MadhuriSarode/BDP/blob/master/ICP6/ScrenShots/a14.png)
![](https://github.com/MadhuriSarode/BDP/blob/master/ICP6/ScrenShots/a15.png)
![](https://github.com/MadhuriSarode/BDP/blob/master/ICP6/ScrenShots/a16.png)
![](https://github.com/MadhuriSarode/BDP/blob/master/ICP6/ScrenShots/a17.png)
![](https://github.com/MadhuriSarode/BDP/blob/master/ICP6/ScrenShots/a18.png)
![](https://github.com/MadhuriSarode/BDP/blob/master/ICP6/ScrenShots/a19.png)

