# Robot vision and navigation
The goal of this minitask is to develop a robot behaviour where the robot patrols between three pre-determined locations, searching for a coloured object at each location. If the robot finds the location, it should trigger its second behaviour and beacon towards the object until it gets close. 
 
The deadline for this minitask is 23:59 Monday 17/11/2025. You will need to demo your code on a robot to a lab TA to get full marks.

# Goals
By the end of this minitask, you should be able to:
1. Create a map for your robot
2. Use the action server to send movement goals and get updates on their completion 
3. Use launch files to manage multiple ROS2 nodes
4. Understand and use ROS2 image topics and messages
5. Use OpenCV to do basic colour slicing on an image

# Before you begin
For this minitask, you will be creating your own packages rather than pulling skeleton code from this GitHub. You will structure your code into two packages (one for navigation, one for vision) and link them using a launch file. 

To start with, you will need to create the navigation package by running `cd ros2_ws/src` (in vscode, after you've started Docker!) and then `ros2 pkg create --build-type ament_python --license Apache-2.0 --node-name nav_node nav_package`. 

Take a look at the package structure that has been created. You will need to edit the `package.xml` and the `setup.py` files to include descriptions of the node, your names, and a few other details. You can use this page on [ROS2 packages](https://docs.ros.org/en/humble/Tutorials/Beginner-Client-Libraries/Creating-Your-First-ROS2-Package.html) to help you understand these files.

# Task 1: Using actions for navigation
## Part 1: making a map

## Part 2: writing your action client
Open the `nav_node.py` file 

# Task 2: Vision with the OpenCV bridge 
## Task 1: creating a vision node and package 

# Putting it together

# On the real robot