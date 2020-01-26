Welcome to the EX4 wiki!
TheMazeOfWazeGame

This project Dealing with the subject directed graphs and contains the classes NodeData, EdgeData, DGraph, Graph_Algo and Graph_GUI. In addition in this project you can actually play a game that implements by class MyGameGUI and even play an automatic game with the help of the auto class In addition, the graph, robots and fruits can be exported to KML file with help of the class KML_Logger.

The class NodeData represents the points in the graph and The class EdgeData represents the edges in the graph.
and both contains a geeters, setters and contractors.

The Class DGraph that implements the interface graph and represents a deliberate weighted graph.
contains the function:

**getNode**-  get a key and return the node_data. 

**getEdge**-   get a key for src and key for dest and return the edge_data.

**addNode**-   get add a new node to the graph with the given node_data.

**connect**- Connect an edge between node src to node dest.

**getV**- This method return a pointer for the collection representing all the nodes in the graph.

**getE**- This method return a pointer for the collection representing all the edges getting out of the given node.

**removeNode-** Delete the node (with the given ID) from the graph.

**removeEdge-** Delete the edge from the graph.

**nodeSize-** return the number of vertices (nodes) in the graph.

**edgeSize-** return the number of edges.

**getMC**- return the Mode Count - for testing changes in the graph.


The class Graph_Algo that implements the interface Graph_Algorithms and represents a collection of algorithms on directedand and weighted graphs.
contains the function:
	
**init**- Init this set of algorithms on the parameter - graph.

**copy**- Compute a deep copy of this graph.
	
**init(String file_name)**- Init a graph from file.
	
**save**-Saves the graph to a file.

**isConnected**- Returns true if and only if there is a valid path from EVREY node to each other node.
	
**shortestPathDist**- returns the length of the shortest path between src to dest.
	
**shortestPath**- returns the the shortest path between src to dest - as an ordered List of nodes.
	
**TSP**- computes a relatively short path which visit each node in the targets List.


The class Graph_GUI that extends JFrame represent graphic interface. in this class you can display a graph, save it, run algorithms on it, and display their results.

The class Fruit and the class Robot represents a fruit/robot for the game.
and both contains a geeters, setters and contractors.

The class MyGameGUI implements runnable and start a game by choose a random scenario number and allows you to view the selected graph with the number of robots that existing in the scenario, in each scenario has a different playing time. In the game you need to collect fruits that exist on certain points in the graph. At the end of the game you can see the amount of points that each robot has accumulated.
contains the function:

**getnumR**-Checks and return how many robots we need in the game.

**addRobot1**- Adds robots to the graph (random).

**initTheGameForRobot**- Initial builds and draws the robots.

**initTheGameForFruit**- Initial builds and draws the fruits.

**findEdgeFruit**-  find where put the fruit on the graph.

**FindXmaxmin**-  find the values of x (min and max).

**FindYmaxmin**- find the values of y (min and max). 

**drawGraph**- draw the graph.

**CloseRobot**-  find the closest robot to the node. 

**searchForDest**- find the closest node to user click.

**refreshGame**- refresh the frame all the time that the game is running.

The class auto implements Runnable let you to choose a scenario number and start a automatic game. This class will place the robots most efficiently in relation to the fruits located on the graph and start the game automatically as efficiently as possible. all this with help of the algorithms in the class Graph_Algo.
contains the function:

**refreshGame**- refresh the frame all the time that the game is running.

**StepForRobot**- take the robot to the best fruit with shortestPath.

**changeRobot**- find the best spot for all the robot to start.

**DrawRobots**- init and draw the robot.

**DrawFruit**- init and draw the fruit.

**findEdgeFruit**- find where is the fruit on the edge.

**getnumR**- return the number of robots.

**drawGraph **- draw the graph.


The class KML_Logger allows export of the graph, robots and fruits to KML File and displays the Robots movement and eating fruits.
contains the function: createFile ,write and closeFile.

Note!!

We have upgraded the project and right now the possibility has been added in the automatic game to start from step 0 and slowly move up to the next steps.
You can also see what is your highlights for each stage and you can see your situation
in comparison to your frind!
 with your friends!

![](https://github.com/talgoldberg/EX3/blob/master/examplePNG.PNG)

This image is for demonstration purposes. it is example of scenario number 15 and there we have 1 robot.
