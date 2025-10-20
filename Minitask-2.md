# Robot Behaviours
In this lab, you will program 3 behaviours and a state machine that will manage those behaviours. Your robot will be able to follow a wall, avoid obstacles, and perform a random walk to find a wall to follow. 

# Before you begin
download skeleton

# Goals
By the end of this minitask, you should be able to:
* Have your robot avoid obstacles using the LIDAR
* Have your robot following a wall using LIDAR
* Implement 3 robot behaviours
* Build a state machine so your robot can use its behaviours 

# Behaviour 1: obstacle avoidance with LIDAR 

## Task 1: using the skeleton to understand LIDAR messages
Firstly, start the TurtleBot simulation using `ros2 launch turtlebot3_gazebo turtlebot3_world.launch.py`, then open up RQT using `rqt`. 

In RQT, use the message type viewer (see Minitask1 if you need a refresher) to find the message type LaserScan. 

Open up the skeleton code `minitask2.py` and find the callback method that processes the LIDAR data. There are 

# Behaviour 2: wall-following with LIDAR 

# Behaviour 3: random walk 

# Linking the behaviours with a state machine 