![](https://www.baeldung.com/wp-content/uploads/sites/4/2022/09/lidar.jpg)

# 1. Introduction

Simultaneous Localization and Mapping (SLAM) is a critical technique in the field of robotics and autonomous systems. This concept allows a robot or an autonomous vehicle to build a map of an unknown environment while simultaneously keeping track of its own location within this environment. Although SLAM was conceptualized as early as 1986 when probabilistic methods were being introduced into AI and Robotics<sup>[1]</sup>, the huge improvements in computer processing speed and sensors in recent decades have made SLAM essential in a growing number of fields.

In this wiki, we will gain a better understanding of this technology by discussing what the problem is about and the intuition behind the solution. Along with that, we will explore the applications of this technology and gain a deeper appreciation for the capabilities that it provides us in the world of autonomous navigation.

## What is SLAM?

SLAM is a computational problem that involves 2 components: 
1. the generation of a map of an unknown environment 
2. simultaneously keeping track of the agent's location within this environment

In the early days of SLAM research, researchers thought that this was a "chicken-egg" problem and that it was not solvable since both parts of the problem were already complex enough by themselves. 
> _How can a robot be able to localize itself if it doesn't know anything about the world it is in? But, how can a robot learn about the world it is in if it doesn't know where it is located?_

However, we now have approximation solution methods to combine odometry data with depth perception data of its environment. As we delve deeper into this subject, it's important to know that SLAM isn't a single system or technological development, but rather a general idea of ...

## Why do we need SLAM?

SLAM serves as a foundational capability for robots to understand and interact with their surroundings. At its essence, SLAM facilitates the creation of a spatial framework within which a robot can localize itself and navigate effectively. This spatial awareness is pivotal for tasks such as object tracking and path planning. By continuously updating a map of the environment, SLAM systems allow robots to track the positions of moving objects, enabling them to anticipate changes and adapt their actions accordingly. This is particularly useful in dynamic environments where obstacles can appear or move without warning.

<img align="left" width="40%" src="https://www.mathworks.com/discovery/slam/_jcr_content/mainParsys3/discoverysubsection/mainParsys3/image.adapt.full.medium.png/1661234198573.png"> 

Moreover, SLAM's role extends to the crucial function of pathfinding — plotting a course from point A to B through an uncharted or changing environment. Whether it's a delivery drone navigating the skyline of a city or a search-and-rescue robot maneuvering through a collapsed building, the ability to plan and follow a path through an intricate, unknown space is vital. SLAM algorithms provide the sensory and computational power to not only create a map in real-time but also to find the most efficient route within that map, adjusting to new data as the environment evolves. This functionality underscores SLAM's importance across a spectrum of applications, from household robotics to industrial automation and beyond.

# 2. The Problem

![System Design](https://www.mathworks.com/discovery/slam/_jcr_content/mainParsys3/discoverysubsection_158176500/mainParsys3/image.adapt.full.medium.png/1661234198941.png)

The SLAM system depicted hinges on a complex interplay between front-end sensor processing and back-end optimization to build a coherent map while accurately tracking the robot's location within it. The front end has the immediate challenge of interpreting sensor data to estimate motion and identify obstacles. This process will inherently have many potential discrepancies due to sensor noise and the dynamic nature of the environment. The back end then takes on the intricate task of reconciling these estimates into a consistent pose graph, which represents the robot's trajectory. 

In SLAM, the primary challenge lies in graph optimization—correcting for the drift and integrating disparate data snapshots into a unified model. The system must iteratively refine this graph to correct any deviations and ensure the robot's understanding of its environment remains accurate, a task complicated by the need to balance computational efficiency with precision.

### What is Odometry

<img align="right" src="http://www.fsd.mw.tum.de/wp-content/uploads/NAV_Odometry.png">

Odometry involves the use of data from motion sensors to estimate changes in an agent's position over time. It's akin to counting steps to guess how far you've walked, but for robots, these "steps" can come from wheel rotations, inertial sensors, or visual cues. Although odometry provides continuous updates, it is prone to accumulation of errors, also known as "drift."

<div style="clear: both;"></div>

### What are PointClouds

Point clouds are sets of data points in space, usually produced by 3D scanners or stereo cameras. These scanners emit various forms of radiation (like laser light) and measure the reflected signals to calculate the distance of objects from the scanner, thus generating a "point cloud" that represents the environment. Point clouds are essential in SLAM as they provide the raw data for the map of the environment that the SLAM system is trying to create.

<div style="clear: both;"></div>

## Intuition

**Ideal Situation** 

<img height="200px" src="https://github.com/180D-FW-2023/Knowledge-Base-Wiki/assets/12295627/a573e3b8-2979-444b-8375-a0f08b63d809">
<img height="200px" src="https://github.com/180D-FW-2023/Knowledge-Base-Wiki/assets/12295627/7ce9b83e-163d-4db9-891d-70a3271bda43">

We start off by approaching this problem naively by considering the behaviors in an ideal world. We will be able to solve the localization part of the problem simply through the odometry data from the robot (left image). At the same time, there will also be no uncertainty or errors in the lidar measurements, which gives the robot perfect information about its surroundings, solving the mapping part of the problem too.

<img height="200px" src="https://github.com/180D-FW-2023/Knowledge-Base-Wiki/assets/12295627/b932225c-28a6-4e50-8696-64130e430fc2">

As the robot drives around the environment, it continues picking up more lidar points about its surroundings and also keeps track of its relative position using its odometry data while doing so.

**Less Ideal Situation - Lidar is accurate but large uncertainty in Odometry**

<img height="200px" src="https://github.com/180D-FW-2023/Knowledge-Base-Wiki/assets/12295627/514c4c79-ba2e-4c96-a815-d343ceb7d4a2">

Now consider our less ideal situation where the lidar is accurate but the odometry sensor isn't as accurate (e.g. wheel slippage is a common source of error for wheel encoders). When the robot moves around in the real world, the computer estimates the point cloud points relative to the odometry, causing mismatch between the ground truth point cloud and the recorded point cloud.

**Using Pose Graph Optimization**

<img height="200px" src="https://github.com/180D-FW-2023/Knowledge-Base-Wiki/assets/12295627/5e2bf290-386e-4734-bd98-07ca566d0a97">

The crux of SLAM algorithms lies in the pose graph optimization solution. In pose graph nomenclature, a "pose" refers to the positional data from the lidar and the odometry at a point in time, and an "edge" refers to the constraints between poses. By optimizing the constraints, we can align the point cloud data between poses to obtain the best approximation possible of the entire environment.

**Loop Closure**

<img height="200px" src="https://github.com/180D-FW-2023/Knowledge-Base-Wiki/assets/12295627/bfffc29d-35b9-4edd-a9d0-c71c41423e99">

Finally, to identify and correct for previously visited areas, we can "close the loop" and reduce cumulative errors in the map and location estimates. This step is crucial for maintaining accurate mapping over time by reconciling the robot's current understanding of its location with past observations.

## Algorithms

As we delve into the realm of SLAM, it is crucial to recognize that while the concept is singular, its implementations are manifold, each with unique complexities and nuances. This wiki aims to impart a foundational understanding of SLAM without delving into the intricate details of specific implementations, which are vast and varied, and often require advanced understanding of robotics, mathematics, and computer science.

Nevertheless, to provide a holistic technical appreciation of SLAM, we shall touch upon a handful of the prevalent algorithms that serve as the backbone for SLAM systems. These algorithms are the intellectual engines that drive SLAM's capability, translating sensor data into actionable insights and coherent maps. Understanding these algorithms, even at a high level, provides insight into the sophistication and challenges involved in SLAM technology.

| **Extended Kalman Filters (EKF)** | **Particle Filters (Monte Carlo Localization)** | **Graph-Based SLAM** |
| ----------------------------- | ------------------------------------------- | ---------------- |
| EKF is one of the pioneering algorithms in SLAM. It addresses the inherent non-linearity of robot navigation by approximating the state and measurement updates. Think of EKF as a navigator who not only corrects the route based on the latest observations but also predicts future positions by smoothing out the erratic nature of sensor data. | With Particle Filters, the SLAM system adopts a probabilistic approach, akin to placing bets on where the robot might be. Each particle represents a guess, and as the robot moves and gathers more sensor data, these guesses are refined, converging on the robot's likely position.| This algorithm is akin to a cartographer's endeavor, wherein a map is drawn as a network of landmarks and paths. Graph-Based SLAM solves the SLAM problem by finding the most probable arrangement of these network nodes that aligns with sensor observations, akin to solving a giant, dynamic puzzle.

# 3. Applications

![Picture 1](https://github.com/180D-FW-2023/Knowledge-Base-Wiki/assets/12295627/5a8aa87e-3496-43cd-9dc8-55733168776f)

SLAM's versatility enables its application across diverse sectors:

- Consumer Robotics: Household robots, like autonomous vacuum cleaners, use SLAM to navigate around homes efficiently, avoiding obstacles and ensuring entire areas are covered.
- Industrial Automation: In warehouses, SLAM allows robots to find and retrieve items, keeping track of both the items' locations and their own.
- Autonomous Vehicles: Self-driving cars use SLAM for navigating roads and adjusting to new environments in real-time.
- Aerospace: Drones and planetary rovers use SLAM to navigate and map terrains in GPS-denied environments such as Mars or the moon's surface.
- Underwater Exploration: Autonomous underwater vehicles use SLAM to explore the ocean's depths, where GPS signals cannot penetrate.

These applications showcase SLAM's ability to empower machines to understand and move through the world with a degree of autonomy that was previously unattainable.

# 4. References

[1] H. Durrant-Whyte and T. Bailey, "Simultaneous localization and mapping: part I," in IEEE Robotics & Automation Magazine, vol. 13, no. 2, pp. 99-110, June 2006, doi: 10.1109/MRA.2006.1638022.
[2] https://www.mathworks.com/discovery/slam.html
[3] https://www.baeldung.com/cs/slam