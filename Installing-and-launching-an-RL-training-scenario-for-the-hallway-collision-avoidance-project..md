Welcome to the openai_ros wiki!

This is a fork of the actual openai_ros package used to collect experience from a gazebo simulator. 
The openai_ros is a toolkit to start, restart, pause, stop existing gazebo simulations using ROS parameter servers. In the current version, it does not support parallelizing the environment for collecting experience from multiple workers. openai_ros acts like an interface between code and gazebo, and lets us use the gazebo simulator like an open ai gym environment (env.step(), env.reset(), etc..)

Read this page before continuing further : [openai_ros](http://wiki.ros.org/openai_ros)

Development consists of 2 stages. First stage is to define the robot, second stage is to define the task. 

The robot_envs folder is where you can find multiple robots and how they interact with the environment : [robot_envs](https://github.com/HareshMiriyala/openai_ros/tree/kinetic-devel/openai_ros/src/openai_ros/robot_envs)

The task_envs folder is where the individual tasks are defined : [task_envs](https://github.com/HareshMiriyala/openai_ros/tree/kinetic-devel/openai_ros/src/openai_ros/task_envs)

For example, take a look at the file : [robot_envs](https://github.com/HareshMiriyala/openai_ros/blob/kinetic-devel/openai_ros/src/openai_ros/robot_envs/hallway_env.py)

This script defines how the segbot interacts with the environment. Moving forward, left, right, etc. 

The task and the associated reward for performing an action is defined in : [task_envs](https://github.com/HareshMiriyala/openai_ros/tree/kinetic-devel/openai_ros/src/openai_ros/task_envs/hallway)


Notice that this way, you only have to declare the robot's environment once in robot_envs and use the same robot for multiple tasks in multiple different environment, or different reward functions. It helps in easy experimentation. 


CODE : 

in your catkin workspace, clone the package inside src/ directory

`git clone --recursive https://github.com/HareshMiriyala/openai_ros`

also clone the package haresh_segbot_hallway to access environment files,train and test scripts : 

`git clone --recursive https://github.com/HareshMiriyala/haresh_segbot_hallway`  

then do a `catkin build` .

USAGE : 

The gazebo world model could be found here : [worlds](https://github.com/HareshMiriyala/haresh_segbot_hallway/tree/master/worlds)

to build your own world, you can build one using building editor in gazebo. I found this link to be a good source to learn how to build a custom world : [gazebo_building_editor](http://gazebosim.org/tutorials?cat=build_world&tut=building_editor). 


