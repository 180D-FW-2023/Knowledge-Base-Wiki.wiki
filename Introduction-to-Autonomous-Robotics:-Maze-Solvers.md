## Sections:
* Introduction
* History of Micromouse
* Fundamentals of Maze-Solving Algorithms
* Algorithm Examples
* Design and Engineering of Micromouse Robots
* Machine Learning and AI in Micromouse Robots
* Challenges and Future Directions
* Conclusion

***

# Introduction
A video shows up on someone's recommended list, and it's labeled "The Fastest Maze-Solving Competition On Earth." It has 16 million views, attracting their attention. It goes in depth into a competition called Micromouse, beginning with a clip where a huge maze is instantly solved in 6 seconds. How could such a tiny device solve a maze in such a short time?

This article is intended to thoroughly explain the concept of Micromouse robots. 

Micromouse robots are small, intelligent vehicles designed to find the most efficient path through a maze, unaided. The maze is a 16x16 grid of cells, and the mouse needs to go from the starting position to the center of the maze. This means that they must keep track of their current position and nearby walls while mapping out the explored areas and determining the optimal route at the same time. They’re a marvel of engineering; creations that fuse mechanical design, electronic circuitry, and computer algorithm development to create a machine capable of navigating incredibly complicated labyrinths. 

On top of being able to even complete these complex processes in the first place, current Micromice are incredibly quick - today’s world record in a Micromouse competition is held by Ng Beng Kiat, whose Micromouse solved its maze in merely 3.921 seconds!

![worldrecordimage](https://github.com/180D-FW-2023/Knowledge-Base-Wiki/assets/78997136/47a683c2-64c0-468f-80a2-9f560c054b4c)

_Reference: https://singaporerecords.com/fastest-robotic-mouse-racer/_

Even though this current technology is extremely impressive, these autonomous robots had to go through years and years of development to get to the point of modernity. In order to understand the ins and outs of Micromouse robots, we must first understand the history behind them.

***

# History
Some time after the concept of Micromouse originated at an IEEE (Institute of Electrical and Electronics Engineers) conference in New York, the first legitimate Micromouse competition was held in 1980, placing its origins back in the mid-20th century. 

After the first competition, the concept exploded. Micromouse events soon gained international popularity, most notably in the United Kingdom, United States, Japan, and throughout other parts of Asia. Iteration after iteration evolved the technology significantly. Now, thanks to the advances over the years, modern Micromouse competitions showcase the absolute cutting edge in sensors, microcontrollers, and artificial intelligence. 

***

# Design and Engineering of Micromouse Robots
Generally, any Micromouse will consist of the same essential subsystems: infrared and/or ultrasonic sensors detect walls, helping the robot navigate. The microcontroller processes sensor data to make decisions. Motors execute these decisions, and the power supply ensures the robot can operate throughout its journey. 

A Micromouse robot's true capabilities is often determined by its components. Every substandard part can cost valuable seconds- a higher quality IR LED or a better tuned motor can easily be the make or break for a winning competition time. 

It’s not only components- material choice matters as well, especially when it comes to higher level competitions, so lightweight materials and compact designs that enhance speed and maneuverability are key. The most successful Micromice tend to cleanly fuse electronic components together with clever mechanical design.

<img width="1097" alt="Screen Shot 2024-01-10 at 5 43 17 PM" src="https://github.com/180D-FW-2023/Knowledge-Base-Wiki/assets/78997136/4afa9336-547b-44cb-bb45-913a505517af">

_Reference: https://globaltronic.pt/en/product/micromouse-kit/_

***

# Fundamentals of Maze-Solving Algorithms
Thus far, we’ve looked at the development of Micromouse technology largely in terms of the physical- the sensor technology, the processors we use, the creative mechanical design. However, no advance in technology could make a Micromouse capable without its essentials: in order to function, the mice need a brain. In other words, they need an algorithm.

The navigation algorithm that lies at the core of any Micromouse robots’ operation is, simply put, a rule-based system engineered specifically to solve mazes. Although simple in theory, these algorithms can get extremely sophisticated. Below, we will discuss some of the most popular maze-solving algorithms used by autonomous robots: DFS (Depth-First Search), BFS (Breadth-First Search), and Flood Fill.

### _Depth-First Search (DFS):_
As one might expect, Depth-First search does exactly that- it explores a tree/graph by going as far as possible along each branch, or to the maximum depth possible, before backtracking. For each branch, the algorithm makes its way down, checking every node, and continues until either it finds its target node or the end of the branch is reached. If said end is reached without finding a node that meets the search criteria, the algorithm backtracks, trying again with the next branch. This process then continues until either the target node is found or all the nodes in the tree/graph have been checked. 

We typically use a stack data structure to implement DFS (although recursion can be used as well). Since stacks are LIFO (Last-In-First-Out), they most effectively support the DFS logic of traversing all the way down one branch before changing to another.

### _Breadth-First Search (BFS):_
In contrast, BFS explores a graph/tree level by level. The algorithm starts from the root node and examines all its neighbors, For each of those nodes, the algorithm will explore their unvisited neighbors- so on and so forth. BFS can be visualized as a sort of ripple effect, beginning from the root node and reaching out to all neighboring nodes layer by layer. Note that since BFS processes nodes in the order that they are encountered, we are ensuring that the earliest discovered paths are the shortest ones.

We typically use a queue data structure to implement BFS. Since queues are FIFO (First-In-First-Out), they most effectively support the BFS logic of checking all the nodes in the order that they were encountered, or level-by-level exploration.

**A Quick Look at DFS vs BFS:**

<img width="386" alt="Screen Shot 2024-01-10 at 5 41 26 PM" src="https://github.com/180D-FW-2023/Knowledge-Base-Wiki/assets/78997136/22a933cf-3c72-4468-a288-7a0dc8387bcf">


Reference: https://www.boardinfinity.com/blog/difference-between-bfs-and-dfs/

### _Flood Fill:_
We would be remiss if we were to discuss the popular algorithms used in autonomous maze-solvers without mentioning Flood Fill. Flood Fill is an extremely popular algorithm due to its accessibility and ease of implementation- and it is commonly used in collegiate projects, Micromouse included. 

Flood Fill works conceptually much like BFS- beginning with a target node, the algorithm expands outward, checking and subsequently filling adjacent nodes should they meet a specific criteria. Generally speaking, it’s a pretty versatile method of determining details about the area connected to a given node, which makes it quite useful for maze discovery. 

Using information gathered about the presence of surrounding walls, a Micromouse using Flood Fill can assign values to each cell in the maze, representing their Manhattan distance. (Manhattan distance is, in essence, the grid-based distance between two points, as found when navigating with only straight segments and right angles.)

This value assignment consequently creates a gradient that guides the robot to its destination, as it can simply follow a sequence of increasing/decreasing values.

**Example of Flood Fill Assignment:**

![floodfillimage](https://github.com/180D-FW-2023/Knowledge-Base-Wiki/assets/78997136/81fb3991-252b-44df-90fe-1daaafa1ef49)

_Reference: https://www.researchgate.net/figure/Flood-Fill-Algorithm-sample-maze-solved_fig1_315969093_

Although these algorithms tend to reign supreme in terms of popularity, they are not the only options for our autonomous maze-solvers. Algorithms like Dijkstra’s and the A* Search Algorithm integrate weighted graphs and heuristic functions, respectively, allowing for even further developments in path selection.

### _Dijkstra's Algorithm_
Assuming that a graph has weighted edges that represent distance of between nodes, with this algorithm, the graph is not traversed arbitrarily through DFS or systematically through BFS. Dijkstra's Algorithm is a greedy algorithm, which means that it always finds the most optimal edge to search based on the weight of the edges. BFS and DFS both relied on all edge weights having equal value, which presents a fundamental difference. The algorithm iteratively chooses the path with the cumulative smallest cost, and after every iteration, the costs are recalculated to progress to the next node. This is continued until the entire graph is traversed, with an optimal shortest path.

Dijkstra's algorithm is best presented with a visualization.

![image](https://github.com/180D-FW-2023/Knowledge-Base-Wiki/assets/85961054/3ebabc57-e313-4261-ac6b-07c560c996ed)
![image](https://github.com/180D-FW-2023/Knowledge-Base-Wiki/assets/85961054/5828a0d9-2942-4e21-9d5f-11fcf0ca73d5)

_Reference: CS180 Discussion_

This shows the shortest paths from the top left node to all of the other nodes, with the minimum weight to each node displayed. At each step, the minimum weight had changed based on node progression. After each step, all of the possible nodes connecting to nodes that have already been explored are evaluated, then the one with the lowest current cost is selected. Eventually, all of the nodes and their edges would be explored.

### _A* Search Algorithm_
The A* Algorithm is widely used in optimization of pathfinding problems, particularly in the field of robotics and AI. This is not an exhaustive search algorithm like BFS, but relies on the heuristic function, which estimates the distance to the goal before the graph traversal begins. Instead of finding the tree of shortest paths, like Dijkstra's algorithm, A* algorithm finds only the shortest path to the goal as well. For each edge of the graph, the weights are how far the nodes are away from each other. For each node, it's the estimated distance to the final goal, or the heuristic. The path is determined by adding the distance and the heuristic weights together from the current explored nodes to the next available nodes, then selecting the lowest weight. Having a good heuristic function will lead the mouse to be able to find the goal much quicker than exploring the entire maze.

![image](https://github.com/180D-FW-2023/Knowledge-Base-Wiki/assets/85961054/670c3681-0196-49cf-af4d-27067b7a0e80)

_Reference: https://www.youtube.com/watch?v=71CEj4gKDnE_

***

# Machine Learning and AI in Micromouse Robots
Of course, as we discuss the algorithms that determine how these robots navigate, we have to acknowledge the growing power of artificial intelligence and machine learning in the field. The inclusion of AI and ML has truly revolutionized Micromouse robots- they are now capable of learning from past experiences, improving further over time. After implementing neural networks and reinforcement learning, we are seeing modern robots adapting to all sorts of different mazes with unexpected proficiency. With the power of AI, the possibilities in this domain seem truly endless.

***

# Challenges and Future Directions
Despite all the progress made, there are still plenty of challenges remaining in the development of Micromice. Much of the speed development throughout the years came from mechanic improvements, such as vacuum fans, and less on algorithms.

A major battle- if not the biggest one- faced in the further development of Micromouse deals with miniaturization. How can we further compress these robots without compromising power? Not only that, what is to be done about the high costs of sophisticated sensors? Development cannot continue without testing, but the price is difficult to pay. Due to this, simulation is playing a growing role, since it allows for extensive testing without requiring (often expensive) physical prototypes. 

***

# Conclusion
Now, all that being said, the development continues. Advancements in robotics and AI are creating even more capable and autonomous Micromouse robots.
Micromouse robots exemplify the rapid advancement in robotics, encapsulating the challenges- and also the difficulties- of the field. Their continued evolution is relevant not only to competitions, but also greatly contributes to the broader landscape of robotics, with exciting implications for much wider spread technology like autonomous vehicles. 
These little machines keep pushing the envelope even further, paving the way for far-reaching, incredible technology in our future.