SOLR usecase:
First create a schema and collection for zomato data set.
1)solrctl instancedir --generate /tmp/zomato_1
2)gedit /tmp/zomato_1/conf/schema.xml
3)solrctl instancedir --create zomato_1 /tmp/zomato_1
4)solrctl collection --create zomato_1
This looks like below picture.
![](https://github.com/anmisha25/bdpexam/blob/master/examss1.PNG)

 