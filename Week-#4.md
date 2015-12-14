# Week 4 Work
This work is mainly related to understanding of the two research papers. Find the links below   
1. http://mkurant.com/publications/papers/PhysRevE_74_036114.pdf  
2. http://mkurant.com/publications/papers/PhysRevLett_96_138701.pdf

## Understanding Research Paper-1
In the very first paragraph of the introduction part, it is pointed out that for every transportation network, both the physical topology as well as the real-life traffic pattern is essential to study the complete view of the network. It also pointed out that earlier authors tried to study the real-life traffic pattern from the physical topology and by studying the **_betweenness_** which assumes that each pair of nodes exchanges the same amount of traffic and in this paper it reasoned by commenting that traffic is always heterogeneous. 

### The Three Different Spaces
**Space of Changes**: Two nodes are connected if at least there is one vehicle stopping at both the stations. This has done in the informal project, where I had taken all the train time tables and stations as nodes and edges if a train is stopping at both the stations. A well connected Graph is formed here. Following the comment the author raised in the paper that "this approach neglects the physical distance between the stations", it is attempted to construct a graph based on the shortest distance from the nodes from rbs website so that we consider physical distance between any two nodes.

**Space of Stops**: Two stations are connected if they are two consecutive stops on a route of at least one vehicle. The Formal project began using the Space of Stops(done as a part of Informal Project) topology as the base network to re-construct the whole network based on the shortest distance between them.

**Space of Stations**: Space of stations is the resulted graph of the previous work. All the short-cut paths are removed from the Space of Stops and the two stations are connected only if the physically connected. This is the graph on which we will be working on.
