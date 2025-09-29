# Using the Docker image on your own machine
We have supplied a Docker image for this module that contains everything you need to get going. 

You can download the Docker image from this [Github page](https://github.com/RobotTeaching/UON-CS-robotlab-simulation-container/tree/main). 

**Important:** make sure you select the correct branch to download from! The "main" branch is for Windows/Linux systems, and the "macOS" branch is for Macs. You can change the branch from the drop-down underneath the repository name: 

<img width="405" height="392" alt="image" src="https://github.com/user-attachments/assets/312a36a9-a8fc-4018-9d65-2e32a7d08ce7" />

# Installing ROS2 on your own machine (advanced)
## Step 1: Install Ubuntu 22.04
The version of ROS2 we use requires you to run Ubuntu 22.04 as your operating system. You can do this by dual-booting your machine, or by using a virtual machine software (such as [VirtualBox](https://www.virtualbox.org/)). You can download an Ubuntu image [here](https://releases.ubuntu.com/jammy/), then install it using your preferred method.

## Step 2: Installing ROS2 Humble
You should follow the installation instructions for Humble, found [here](https://docs.ros.org/en/humble/Installation.html). We would recommend using the deb packages for this module, rather than the pre-built binary. 

## Step 3: Installing TurtleBot3 packages
The TurtleBot3 install pages cover the installation you need on your "remote PC" and on your physical TurtleBot. The "remote PC" in this case is your install of Ubuntu. Since you will be using simulation only, you should only follow the below instructions:

Follow steps 3.1.3 to 3.1.5 from the [Quick Start Guide](https://emanual.robotis.com/docs/en/platform/turtlebot3/quick-start/).

Follow all steps in the [Simulation Guide](https://emanual.robotis.com/docs/en/platform/turtlebot3/simulation/). 

If you can run the simulation, you have successfully installed everything!