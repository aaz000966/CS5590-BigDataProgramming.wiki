
## Hello and Welcome!
Zakari, Abdulmuhaymin. Class ID of 25

***

###  Team Members 

Roshini Varada         --Facebook Mutual Friends

Zakari, Abdulmuhaymin  --Youtube analysis

Sarika Reddy Kota      -- Hive Use case

Pallavi Arikatla       -- Solr use case

***
### links

Use-case1 -FacebookMutualFriends
Project-link -https://github.com/RoshiniVarada/BDP_Projects/tree/master/Case1-FacebookMutualFriends

Wiki-link-https://github.com/RoshiniVarada/BDP_Projects/wiki/Case1-FacebookMutualFriends

Use-case2-YouTubeAnalysis
Project-link-https://github.com/RoshiniVarada/BDP_Projects/tree/master/Case2-YouTubeAnalysis

Wiki-link-https://github.com/RoshiniVarada/BDP_Projects/wiki/Case2-YouTubeAnalysis

Use-case3- Hive_UseCase
Project-link- https://github.com/RoshiniVarada/BDP_Projects/tree/master/Case3_HiveUseCase

Wiki-link- https://github.com/RoshiniVarada/BDP_Projects/wiki/Case3_Hive_Usecase

Use-case4- Solr_Usecase
Project-link- https://github.com/RoshiniVarada/BDP_Projects/wiki/Case4-Solr

Wiki-link- https://github.com/RoshiniVarada/BDP_Projects/wiki/Case4-Solr


***
Welcome to this part of the wiki where we will present the process of solving the Case-2 of project-based exam-1.

### Idea
The idea is the project, in general, is to perform the methods and technologies we've learned so far in the class of Big Data Programming on real-life scenarios such as this one. The Hadoop echo system was made to support this amount of gigantic datasets that require a lot of processing powers and smart algorithms such as MapReduce approaches, and this is what we implement to solve this issue in particular. Other products like Hive and Solr are also beneficial to the project as well and they will be presented in the next wiki pages of the project to facilitate solving those tasks.
***
### Usage in Today's world
This project as many ICPs we have faced so far in this class discusses and benefits from many products of Apache that were designed to handle the fairly new trend of computer science, BIG DATA. Taking the well-famous MapReduce method as an example, the developers will be able to process a huge amount of datasets across a cluster to make many studies, queries, and patter extraction from over them. The thing that was not really accessible before, these days however and after deploying these magnificent file systems, It's really possible to make such data pressing and not only locally, but on deployed systems that run on-premise in the services' clouds.
Please note that this wiki describes the part I've worked on from the project entirely.

***


In this case, the team will make analytics and studies on top of a youtube dataset that was provided by the instructor. The first thing that will well see is a small description of the dataset.


### DATASET:


![](https://raw.githubusercontent.com/RoshiniVarada/BDP_Projects/master/Case2-YouTubeAnalysis/Screenshots/Annotation%202020-06-29%20221215.jpg)

This dataset was dragged from youtube, and it has many columns. We will be focusing on several columns from this dataset that serve our purpose of solving the required tasks or cases.
The columns description are can be represented as the following:
*  Column 1: Video id of 11 characters.
*  Column 2: uploader of the video
*  Column 3: Interval between the day of establishment of YouTube and the date of uploading of the video.
*  Column 4: Category of the video.
*  Column 5: Length of the video.
*  Column 6: Number of views for the video.
*  Column 7: Rating on the video.
*  Column 8: Number of ratings given for the video
*  Column 9: Number of comments done on the videos.
*  Column 10: Related video ids with the uploaded video.

### Problem Statement 1:
in this segment of the tasks, the team should work on a Hadoop job that built on top of the famous MapReduce approach to try extracting the top 5 categories with the maximum number of videos uploaded, and this is according to the dataset we have available.

![](https://raw.githubusercontent.com/RoshiniVarada/BDP_Projects/master/Case2-YouTubeAnalysis/Algorithm/Untitled-1.png)

before going deep on the technical part, let us see a glance of the MapReduce methods:

![](https://github.com/RoshiniVarada/BDP_Projects/blob/master/Case2-YouTubeAnalysis/Screenshots/Annotation%202020-06-29%20221306.jpg)

Here, the map method contains a "line" variable and a list of strings that will possess each column of the dataset other than the usual configuration. with a small if condition to check the validity of the lines fetched to make sure they contain more than 5 columns since not every row available in the dataset is well represented, set the targeted column variable to column 4 (the category of each video) and wire the context with that column, number 1);

The Reduce method, however, reduces those calculated IntWritables which are basically ones across the categories. The thing that will result in having each category with the number of videos available in it and this is the end of the program.

finally, this is the main method and it contains the normal Hadoop packaging configuration:

![](https://github.com/RoshiniVarada/BDP_Projects/blob/master/Case2-YouTubeAnalysis/Screenshots/Annotation%202020-06-29%20221324.jpg)

Another glance of the configuration tab with the arguments input and output to be passed to Hadoop Jar handler

![](https://github.com/RoshiniVarada/BDP_Projects/blob/master/Case2-YouTubeAnalysis/Screenshots/Annotation%202020-06-29%20221557.jpg)

This is the results of Job 1 after running the previous Java class:

![](https://github.com/RoshiniVarada/BDP_Projects/blob/master/Case2-YouTubeAnalysis/Screenshots/Annotation%202020-06-29%20221519.jpg)

As it is obvious, The results are ready to be handled. However, the team was not very satisfied with the results of the job since the dataset itself is not well-formatted. So we've created a small python application to reformat the output in a better way and have better reads this time.

python TOCVS application:

![](https://github.com/RoshiniVarada/BDP_Projects/blob/master/Case2-YouTubeAnalysis/Screenshots/Annotation%202020-06-29%20221648.jpg)

This app reads the output and reformats it to a new file called "part-r-00000.csv." the new results of this file are as the following:

![](https://github.com/RoshiniVarada/BDP_Projects/blob/master/Case2-YouTubeAnalysis/Screenshots/Annotation%202020-06-29%20221703.jpg)

Finally, we've used the terminal to call the sort command, sort the top 5 lines from the file, numerically reversed order by the second column:

![](https://github.com/RoshiniVarada/BDP_Projects/blob/master/Case2-YouTubeAnalysis/Screenshots/Annotation%202020-06-29%20221822.jpg)

This concludes the statement-1.
 ***

### Problem Statement 2:

In this statement, the team should work on another job that will extract the top 10 rated videos on YouTube according to this dataset. So since we know the procedure, let us see the Map method of this job:

![](https://github.com/RoshiniVarada/BDP_Projects/blob/master/Case2-YouTubeAnalysis/Screenshots/Annotation%202020-06-29%20221930.jpg)

The map method is pretty straight forward, We're reading the dataset as the last statement, line by line, storing those columns in a string list, and loping through those lines to store the ratings of these videos after checking two conditions. The first condition is to make just that the line has the required column and the second one is to make sure that it is a floating value using a regular expression.

Now, The Reduce method:

![](https://github.com/RoshiniVarada/BDP_Projects/blob/master/Case2-YouTubeAnalysis/Screenshots/Annotation%202020-06-29%20221944.jpg)

By using this reduce method, we simply sum the total number of rating values and divide the result by the number of records available to calculate the average number of each video, and this is how the reduction process is done, by each VideoID as it's mentioned.

A small note to mention is the fact that the results will now be held by the folder output2 as you can see in the configuration tab of this Java class.

![](https://github.com/RoshiniVarada/BDP_Projects/blob/master/Case2-YouTubeAnalysis/Screenshots/Annotation%202020-06-29%20222110.jpg)

The job after running the file:

![](https://github.com/RoshiniVarada/BDP_Projects/blob/master/Case2-YouTubeAnalysis/Screenshots/Annotation%202020-06-29%20222222.jpg)

The new folder:

![](https://github.com/RoshiniVarada/BDP_Projects/blob/master/Case2-YouTubeAnalysis/Screenshots/Annotation%202020-06-29%20222314.jpg)

The result:

![](https://github.com/RoshiniVarada/BDP_Projects/blob/master/Case2-YouTubeAnalysis/Screenshots/Annotation%202020-06-29%20222402.jpg)

And finally, we will call the sort command again on Linux to get the top 10 video IDs order by the second column, numerically reversed:

![](https://github.com/RoshiniVarada/BDP_Projects/blob/master/Case2-YouTubeAnalysis/Screenshots/Annotation%202020-06-29%20222443.jpg)


***


### Challenges 
When it comes to challenges, I was favored that everything went smoothly in this segment of the project. The thing that worths mentioning is that Hadoop itself requires many configurations since I've used a self-installed version and not the one included with the virtual image of Cloudera. This made the starting point of the development a little bit late, but everything run perfectly once we had the environment ready to go. Another thing to mention here is the MapReduce job default set up where we need to handle the files that will be entered to Hadoop file system properly and that can be done by writing the suitable conf variables in the main methods of our java classes as well as a flawless code on both map and reduce methods. Lastly, the remote communication between my team and I is no the best way to get such a project done perfectly, but this is the best thing to achieve under the current circumstances.


***

This concludes the statement-2, please refer to Case 3 to see the Hive job solution process.