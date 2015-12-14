# Week 2 Work
Well, week #2 work starts with two major modifications to the week#1 work. Below are the two.

1. RoboBrowser module will not help in getting the complete results

2. But the good part, is that Selenium library is to rescue

## Very Briefly
This week's work is comprised of extracting the complete data from the link and Storing them as well. As there are javascript functions that are needed to called(for the drop-down elements), for which previous library, RoboBrowser proved to be helpless. And thus, Selenium library was used to get the work done(yeah, after a lot of research[Ohh, used a bigger word here, but ok, for the work that was put, before finally reaching to Selenium] and performing mock-trails using other libraries). 

## Serious Work
Now the another problem(which is in fact the CORE work of this week) is: "How to STORE the data? What Data structure will help? And how to access the data EFFICIENTLY(intention is to decrease the usage of Selenium to extract the data, as Selenium is taking a lot of time)?"

In order to make Selenium to make faster, PhantomJS was used, which helps in bypassing the opening of the FireFox, or any other Browser. As of now to experiment, "SPACE OF STOPS" topology is being used to make the work done. And also to divide the work in chunks and then assemble the results, Pickle library of python is used to store the data structure for the part of the work done, which helps to schedule work accordingly

## Experimenting with Space Of Stops
Firstly, Space of Stops is a network topology where two stations are connected if a train if they are consecutive or neighbours to each other and at least one train should pass through them. Say Amaravati Express, which starts at Vascodagama and the next stop is Madgaon, for this, vasco and Madgaon are considered as vertices with an edge between them. 

From this topology, all[DISTINCT] the edges are taken, and that is used as the final list of stations which will be worked upon.(refer qw2.txt file for these edges)

## Working with selenium
All the final edges, obtained from the previous step, are used to find the Shortest paths using the URL provided. The Resultant HTML page is saved with a file name [following this model] SOURCE;DESTINATION.html. This step is done in order to save the work done, and also as the direct retrieval from the website takes a lot of time.
For every edge, one html page is generated[refer the FormalWork folder for the html pages][see 1Work.py file to go through the program written for this]

## Using Beautiful Soup
Beautiful Soup is used to extract the required information [As of now, only Station codes and the intermediary distance is extracted]. The main information that is needed is stored more priorly is the station codes and the intermediate distance for every edge. A Data Structure has been designed in order to store the entire information, extracted and to construct a graph from it.

## Using the Data structure
The Data Structure is designed as described below
Dictionary of Dictionaries, where the keys will be the Station Codes. The model can be best described as

{SOURCE1 : {DESTINATION1 : DISTANCE1, DESTINATION2: DISTANCE2, DESTINATION3: DISTANCE3 ...}, SOURCE2:{DESTINATION1 : DISTANCE1 ...} ... }

The Entire data structure is pickled, so that the entire elaborate and long process to get that Data Structure
is no longer required.[Refer createDict.py to view the code and pickledDict.p to get the data structure]

## Working with Dijkstra Algorithm
Dijkstra Algorithm is used to get the Shortest path needed. The Data Structure described above was used to design the whole graph and the Dijkstra's algorithm is used to get the Work Done!!!

## Problems Faced
> 1) The site is not working now... This is the biggest problem, though I have saved all the required pages, it is difficult to progress without the site working.
 2) To maintain the database, I couldn't figure out, what schema to be used, as there are a lot of stations,         nearly 10000 stations and storing entire information would lead to 10000C2 rows, which is indeed a large     database and time required to fetch that data is very great. 
3)The Best way, I could think of is this, though I believe there are other ways to do better.[suggestions    required]

## Accomplishment
> Intermediate stations has also been retrieved, but hadn't done for all, as the site is not working now.
> Now can get the Shortest path from the graph data structure designed


## Comments
> Work done till now is good. It is covering all the major stations and the network is working fine

## Next Objective
> Compare the Space Of Stops nodes with that of the nodes in the network
Compare the Shortest distances from the formal and the informal project 


## Remarks
> Review the Kurant Research paper again




  