# What is git?
Git is a _version control_ tool: it allows you to track changes to your code and collaborate with team-mates. We will be using the CS GitLab server, which is where you will store your code so you can access it outside of the lab (using git). This page will take you through the git basics you will need to complete this course, although there is further reading at the end of the page if you want to improve your git skills. 

We will go through the following skills:
1. Cloning a git repository
2. Making a new repository in GitLab
3. Linking the repository on the machine (local) to your GitLab repository (remote)
4. Committing code changes to the repository 

Git is installed on all lab machines in CS, including in B85. You may wish to install git on your personal machine so you can work on your code outside of the lab. You should follow the install instructions on the git website. 

There a few similarly-named tools that we'll be using and talking about in this tutorial, so you may find these definitions handy:
* **git** is the name of the version control tool itself. It's what provides you with the git commands we'll be using.
* **GitHub** is the name of the website that the COMP4034 tutorials are hosted on (this website!). It is a website that implements git protocols and provides repositories (places to store your code).
* **GitLab** is the Computer Science internal git server. It's like GitHub, but private and accessible only to CS staff and students. You will be given a team space where you can create a repository for your code. 

# Cloning a git repository
**Before you start:** we will be using the Linux command line during this module. If you are not familiar with the command line, you can find resources at the bottom of this tutorial to help you - as you work through the tutorial, make sure to look up any commands you're not familiar with. 

The first step when working with git is often to use `git clone`. This creates a copy of a remote (on the Internet) repository on your local machine. Follow these steps to get a copy of the COMP4034 code onto your machine:
1. Open a terminal window (you can find the terminal by clicking the grid of 9 dots in the bottom left of the screen)
2. You need to move into the directory where you want the code to go. This will be inside the `src` folder of your ROS2 workspace. In the terminal, type `cd ~/[ROS2_ws]/src/` and press the Enter key
3. Now in the terminal, type `git clone https://github.com/RobotTeaching/COMP4034_AUT_2526.git` and press Enter

Congratulations! You have successfully cloned the code from our GitHub onto your local machine. This is a good opportunity to practice your command line skills ;) try exploring your newly-downloaded repository using `cd` to change directories and `ls` to list directory contents. 

# Making a new repository in GitLab
**STOP!** Before you complete this section you will need access to GitLab! You should sign-in to GitLab to activate your account. If you receive any kind of error message, email Liz with your student ID and your IT login name. 


# Useful links
[Download git and access git tutorials](https://git-scm.com/) 

[Git cheat sheet](https://education.github.com/git-cheat-sheet-education.pdf)

[Ubuntu terminal tutorial](https://help.ubuntu.com/community/UsingTheTerminal)

[Linux command line cheat sheet](https://phoenixnap.com/kb/wp-content/uploads/2023/11/linux-commands-cheat-sheet-pdf.pdf)