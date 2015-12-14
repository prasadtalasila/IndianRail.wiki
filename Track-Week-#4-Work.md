## Some Errors in the data retrieved
Earlier Inter-Distance was considered from the result page obtained from the shortest path website. But it has some errors. For Example, Check for WL->MLY, the inter-distance between BG to BN is given as 98.xx while it is much less. So, it was required to re-run the whole thing, and this time the Cumulative Distance was considered as this is more reasonable and accurate than the previous.

## Constructing a Physical Graph
1. Re-processed for all the edges whose weight(the inter-distance) is more than 4
2. Assumed 4 as the minimum distance between any TWO MAJOR STATIONS, where the train is stopping at BOTH the stations
3. Replaced such edges by the actual path retrieved from the weblink
4. All edges have now reasonable weight
5. Since, the data has extracted from different sources, it has become slightly heterogeneous
6. In order to accommodate more number of nodes, etrain.com website was used to get info regarding the stations and thus, some results are such that their inter-distance is reasonably high
7. But these are less prior stations and they do not work in rbs website

## Adding a few nodes from the Space of Stops which are missing in the Physical Graph
Since, it was restricted that number of the edges in both physical and the logical graph has to have same number of nodes, it was attempted to manually add info regarding 18 such stations which were missing in the Physical Graph. But, proper care has been taken to add the nodes such that this new node is neighbour to atleast two other nodes and the distance between both the nodes is considerably less.

## Logical Graph
As instructed in the paper, Logical Graph is constructed, based on the timetables, obtained during the Informal project. Those time-tables are processed in order to from a Logical Graph. The weights of such Graph is the number of trains passing between those two stations.

## Statistical Data
* The Total Number of Trains 2010.
* The Number of nodes are 8458.
* The total number of Edges in the Physical Graph are 8847.
* The number of Edges in the Logical Graph is 5683.
* The Diameter of the Physical Graph is 585.

## Problem with the Connectivity
As, there are different divisions in the railways, the physical Graph, thus obtained, is not a connected component as a whole, but has a very few(5 I remember) connected Components. Work has done to make them a connected Component as a whole

## Computed
* Real Load
* Node Degree
* BetweenNess

## Small Pending Work
A small work is pending, though work has done in implementation details, it is making the computer hang, as there are 8500 nodes as of now, and all pairs shortest path is n-cube algorithm and it is taking a lot of time. But will be done taking suggestions after the next meeting. It is not of a great use though. 

## Comments
After next meeting!!!

## Suggestions
After next meeting!!!