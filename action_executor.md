# Action Executor

## Overview

The Action Executor is in charge of supervising robot actions. It receives actions to execute and stop or suspend orders from the robot decision and calls lower level modules to perform the given action in the best possible way.

[[images/ActionExecutor.png]]

For each action to execute, the action executor:
* checks its precondition and find the possible refinement for high level objects
* plans the necessary trajectories
* executes the action
* aplies/checks the post conditions

## Available actions

The actions currently implemented are:
* Pick
* Place
* Drop
* Move to (an arm configuration)
* Place reachable (by an agent)
* Scan
* Pick and drop
* Pick and place
* Pick and place reachable

## Action server, services and topics

### Action server

The node is composed of an action server which allows the robot to execute an action.   
The definition of the action can be found [here](https://github.com/laas/supervisor/wiki/supervisor_msgs#action)

### Provided services

* _action_executor/stop_: allows to stop the execution of the current action ([std_srvs/Empty](http://docs.ros.org/jade/api/std_srvs/html/srv/Empty.html)).

### Published topics
* _/action_executor/current_robot_action_: current action of the robot ([supervisor_msgs/Action](https://github.com/laas/supervisor/wiki/supervisor_msgs#message))
* _/data_manager/add_data/previous_actions_: add the action the robot just performed (or failed to perform) in the previous action ([supervisor_msgs/ActionsList](https://github.com/laas/supervisor/wiki/supervisor_msgs#message)).
* _/gtp/trajectory_: replace the publisher of gtp when we are working of pre-computed trajectories to execute ([gtp_ros_msgs/GTPTraj](https://github.com/laas/gtp_ros_msgs)).

### Suscribed topics

* _/agent_monitor/factList_: facts list from the agent monitor node, used to monitor the human distance to the robot and objects of interest during execution ([toaster_msgs/FactsList](https://github.com/laas/toaster)).
* _/human_monitor/current_humans_action_: actions list from the agent monitor node, used to check conflicts with the humans actions ([supervisor_msgs/Action](https://github.com/laas/supervisor/wiki/supervisor_msgs#message)).
* _/gtp/ros_trajectory_: trajectories published by gtp, used to save trajectories in the _save_ mode ([gtp_ros_msgs/GTPTraj](https://github.com/laas/gtp_ros_msgs)).

## Parameters

* _noExec_: if true, the robot does not realy execute the action (to be used in simulation, bool)
* _noPlanning_: if true, the robot does not plan for the action to perform (to be used in simulation with _noExec_ at true, bool)
* _saveMode_: flag to indicate if the robot should save or load the trajectories (string: save, none or load)
* _saveFilePath_: path to the file where the trajectories should be saved (string)
* _action_executor/restPosition/(right/left)_: gtp rest positions for the robot arms (string)
* _action_executor/shouldUseRightHand_: flag to impose the use of the right arm during action execution (bool)
* _action_executor/nbPlanMaxGTP_: nb max of time trying to get a plan from gtp (int)
* _action_executor/humanSafetyJoint_: human joint to monitor for safety during action execution (string)
* _action_executor/safetyThreshold_: distance to human safety joint under which one the robot should stop (double)
* _action_executor/toWatchThreshold_: distance to human safety joint under which one the robot should find an other object refinement (double)
* _action_executor/gripperThreshold_: value under which one a gripper is considered empty (double)
* _timeScan_: time to scan an object in sec (used by the scan action, double)
* _timeWaitScan_: time to wait for the head focus before scaning an object in sec (used by the scan action, double)
* _planningSupport/"object"_: for a place action, the name of the object will be replace by this parameter for planning (string)
* _points/"support"/"object"/(x/y/theta)_: precise 2D emplacement where to place an object on a support (used for planning, double)
* _action_executor/humanCost_: name of the human considered to compute costs (string)
* _action_executor/uniqueSupports_: list of support which can only have one object on it (vector<string>)

## How to add a new action

To add a new action to be executed by the robot you should:
* create a new class which inherit from VirtualAction (include/action_executor/Actions/<action>.h and src/Actions/<action>.cpp, with action the name the action to implement)
* templates to fill this new class can be founds in include/action_executor/Actions/template.h and src/Actions/template.cpp
* add the new .cpp in the CMakeList
* add a dependencie to the .h in include/action_executor/action_executor.h
* add a new case in the function initializeAction of src/action_executor.cpp

## How to work with pre-computed trajectories?

For actions which need motion planning, it is possible to save the computed trajectories for a given action and then replay this same action with the same trajectories.

To save the trajectories of a given action, the node should be run with the parameter _saveMode_ to _save_. The trajectories will be saved in a .yaml file (path to give in the _saveFilePath_ parameter). Then, to replay these trajectories, the .yaml file should be loaded in the ros parameters (e.g. include it in the launch file) and the node should be run with the parameter _saveMode_ to _load_.

To simply use the node without saving or loading trajectories, the _saveMode_ parameter should be set to _none_.