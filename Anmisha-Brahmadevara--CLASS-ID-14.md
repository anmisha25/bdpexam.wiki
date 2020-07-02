SOLR usecase:
First create a schema and collection for zomato data set.
1)solrctl instancedir --generate /tmp/zomato_1
2)gedit /tmp/zomato_1/conf/schema.xml
3)solrctl instancedir --create zomato_1 /tmp/zomato_1
4)solrctl collection --create zomato_1
This looks like below picture.
![](https://github.com/anmisha25/bdpexam/blob/master/examss1.PNG)
Next we add the required fields to the schema.xml and it goes as below.
![](https://github.com/anmisha25/bdpexam/blob/master/exam3schema.PNG)
Now we copy csv file and then paste to the solr collection to load the data.
![](https://github.com/anmisha25/bdpexam/blob/master/exam2dataload.PNG)
Query 1: Displaying all the restaurants with japanese cuisine.
![](https://github.com/anmisha25/bdpexam/blob/master/examquery1.PNG)
Query 2: Displaying the restaurants name and their cities with the indian currency and average cost is between 300 to 700.
![](https://github.com/anmisha25/bdpexam/blob/master/examquery2.PNG)
Query 3: Displaying restaurants name,city,currency and votes of the restaurants whose votes are more than 5000.
![](https://github.com/anmisha25/bdpexam/blob/master/examquery3.PNG)
Query 4: Displaying restaurants which have rating texts as very good.
![](https://github.com/anmisha25/bdpexam/blob/master/examquery4.PNG)
Query 5: Displaying restaurants having ratings greater than 4 and votes greater than 5000.
![](https://github.com/anmisha25/bdpexam/blob/master/examquery5.PNG)
Query 6: Displaying restaurants that are delivering online currently.
![](https://github.com/anmisha25/bdpexam/blob/master/examquery6.PNG)
Query 7: facet on the country codes.
![](https://github.com/anmisha25/bdpexam/blob/master/examquery7-1.PNG)
![](https://github.com/anmisha25/bdpexam/blob/master/examquery7-2.PNG)
Query 8: Displaying restaurants that have ratings more than 4.5 in both Hyderabad and Bangalore.
![](https://github.com/anmisha25/bdpexam/blob/master/examquery8.PNG)
Query 9: Displaying latitudes and longitudes of the restaurants having seafood cuisine in India.
![](https://github.com/anmisha25/bdpexam/blob/master/examquery9.PNG)
Query 10: Displaying restaurants that are not rated or low rated are displayed below.
![](https://github.com/anmisha25/bdpexam/blob/master/examquery10.PNG)
problem statement2:
reducer side:
![](https://github.com/anmisha25/bdpexam/blob/master/reducer.txt)
![](https://github.com/anmisha25/bdpexam/blob/master/reducer.PNG)


# part-4:
##  Idea of the project:
### The idea of the project is to study and execute Mapreduce on given data like Facebook friends list, Youtube data set analysis and on zomato queries using solr and hive.

## Usage of the project.
### On youtube,when people upload different categories of videos,we can filter them according to the uploaded category,watched category and highest rated category of videos for processing of recommendations.And when it comes to facebook, we can look at our friend's mutual friends list and gets updated based on increasing connections.And In case of Zomato,we can look into different patterns of data by querying the given Zomato Dataset.
## portion of the project I worked on
### I worked on problem 3 solr usecase. Writing queries on given zomato dataset and filtering the restaurants by their ratings,average costs,locations and votings for a given restaurant.
## Challenges faced during the project
### I faced a bit of challenge during the queries and in schema changes,Initially i did it wrong then corrected it.
## Integrations
### we all worked on our parts individually so there is no scope of integration.



 









 