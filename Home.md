# SUPERVISOR WIKI (Under construction!)

If you can't find an answer in this wiki, you can open a new issue [here](https://github.com/laas/supervisor/issues)

## Overview
This supervisor has been conceived in the context of a global architecture for Human-Robot Interaction. Its aim is to enable the robot to execute Joint Task with human(s). It is, amoung other, the one in charge of deciding when and how to act or which information to give to the human partner. To do so, it communicates with the other modules of the architecture.

The supervisor is composed of several ROS modules which interact as described in the following figure through topics (data in the figure) and services.

[[images/ArchiSup.png]]

Here are the composing modules of the supervisor:

* [action_executor](https://github.com/laas/supervisor/wiki/action_executor): this module is an action server allowing the robot to execute high level actions (e.g. pick or place).
* [dialogue_node](https://github.com/laas/supervisor/wiki/dialogue_node): this module is a basic module meant to deal with the lack of a more serious one to manage dialogue.
* [goal_manager](https://github.com/laas/supervisor/wiki/goal_manager): this module allows the robot to manage the possible goals it has to perform.
* [human_monitor](https://github.com/laas/supervisor/wiki/human_monitor): this module allows to recognize basic high level actions of the humans (e.g. pick or place).
* [mental_states](https://github.com/laas/supervisor/wiki/mental_states): this module allows to estimate the mental states of the human partners of the robot.
* [plan_elaboration](https://github.com/laas/supervisor/wiki/plan_elaboration): this module allows to go through the process of getting a plan for a given goal
* [plan_maintainer](https://github.com/laas/supervisor/wiki/plan_maintainer): this module allows to maitain the currant plan of the robot.
* [robot_decision](https://github.com/laas/supervisor/wiki/robot_decision): this module allows the robot to decide which action to execute and which information to give.
* [simple_head_manager](https://github.com/laas/supervisor/wiki/simple_head_manager): this module is a first simple version of the non-verbal behavior module. It concerns for now only the head of the robot.

There are also few other modules which are not represented in the figure:

* [supervisor_msgs](https://github.com/laas/supervisor/wiki/supervisor_msgs): this module contains the definition of all messages, services and actions used by the supervisor
* [data_manager](https://github.com/laas/supervisor/wiki/data_manager): this module allows to concatenate data from different modules into single topics
* [graphical_interface](https://github.com/laas/supervisor/wiki/graphical_interface): this module brings a graphical interface to the supervisor
* [launchs](https://github.com/laas/supervisor/wiki/launchs): this modules contains all launch files and scripts useful to use the supervisor as well as some generic parameter files.
* [tests](https://github.com/laas/supervisor/wiki/tests): this module contains classes to test different parts of the supervisor

## How to install the supervisor?

To do so, go to your [catkin workspace](http://wiki.ros.org/catkin/Tutorials/create_a_workspace).
You may need first to get catkin [cmake_module](http://wiki.ros.org/cmake_modules). Then use the following commands:

```shell
> cd ${CATKIN_PATH}/src
> git clone https://github.com/laas/supervisor.git
> cd ..
> catkin_make
```
## Dependencies

* [ros]( http://www.ros.org/)
* [catkin](http://wiki.ros.org/catkin)
* qt4 (only for the graphical interface)
* [toaster](https://github.com/laas/toaster)
* [HATP](https://www.openrobots.org/wiki/HATP)
* [GTP](https://github.com/laas/gtp)
* [PR2motion](https://git.openrobots.org/projects/pr2motion-genom3)