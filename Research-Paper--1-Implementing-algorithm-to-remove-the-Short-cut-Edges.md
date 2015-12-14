## Two Phases
1. Initialization
2. Deleting Short-Cut Edges
Please Check AlgoDev.py file for this present in the Week #5 folder.

## Initialization
From the EdgesTrains.csv file which has three columns - TrainNum Station1 Station2. Station1 and Station2 are two nodes and it every line represents a edge. This is the data what we got from the Space Of Stops Topology. Now we get all the Unique Edges and construct a graph (here we consider it as the Undirected as mentioned in the paper). Another most IMPORTANT thing we require is that the ROUTES. I used a data structure - LIST OF LISTS. Lets call the Routes. The length (the main[outer] list) of the this ROUTES is the no. of the Trains. We store all the routes covered by the trains in that data structure. We do require this for finding the Short-Cut Edges.

## Logic Implemented to get the Routes
0. Yes the Zeroth step is to use variable TrainNum and assign it to some value
1. For every edge in the file, get the train number first
2. Check if that train number is same as that of the TrainNum variable
3. If it is, then just build a new list for the route
4. In the program indRoutes(individual Routes) variable grows for every new route
5. And when the Train Number changes this means that old Route is completed
6. Append this indRoutes list into the ROUTES list

## Deleting the Short-cut Codes
1. For every edge check whether it is short-cut or not
2. If it is a short-cut remove it.
3. And if it is not, preserve it.

## Checking if an edge is ShortCut or not
1. Iterate through all the Routes
2. Find all such Routes where there are intermediate stations between two stations (e1 and e2) of the Short-Cut Edge(e1-e2)
3. Return all such Routes
4. If nothing is returned then it is not a shortcut

## Logic Implemented for Checking Short-cut
1. In the checkShortcut function, ROUTES data structure is used.
2. For every route present in the routes, we check if either e1 and e2 is found
3. If one is found we trigger (used a triggered variable to depict that one node is found and another is yet to be found)
4. We build the intermediate_path between two nodes by iterating.
5. If the intermediate_path length is less than 2 then it is not a short-cut else it is a short-cut
6. Finally all such paths are returned.

## Comments
After the next meeting!!!
