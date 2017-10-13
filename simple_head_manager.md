# Simple Head Manager

## Overview
This module is a first simple version of the non-verbal behavior module. In the current supervisor version, only the robot head behavior is concerned, but other types of non-verbal behaviors can be envisioned. 

[[images/NVBehavior.png]]


## Services and topics

### Provided services

* _simple_head_manager/look_at_: to use for the robot head to look at an entitity (object or part of a human body) ([supervisor_msgs/String](https://github.com/laas/supervisor/wiki/supervisor_msgs#services))

### Published topics
* _/simple_head_manager/focus_: name of the entity the robot is currently looking at ([std_msgs/String](http://docs.ros.org/api/std_msgs/html/msg/String.html))

### Subscribed topics
* _/action_executor/current_robot_action_: current robot action ([supervisor_msgs/Action](https://github.com/laas/supervisor/wiki/supervisor_msgs#message))
* _/human_monitor/current_humans_action_: current humans actions ([supervisor_msgs/ActionsList](https://github.com/laas/supervisor/wiki/supervisor_msgs#message))
* _/mental_states/previous_actions_: previous actions of all agents ([supervisor_msgs/ActionsList](https://github.com/laas/supervisor/wiki/supervisor_msgs#message))
* _/dialogue_node/isSpeaking_: true is the robot is currently speaking ([std_msgs/Bool](http://docs.ros.org/api/std_msgs/html/msg/Bool.html))

## Parameters

* _defaultTarget_: name of the target to look at by default (string)
* _speakingTarget_: name of the target to look at whenever the robot is speaking (string)
* _headJoint_: name of the TOASTER joint for a human head (string)
* _shouldMove_: true if the robot should realy move its head (bool)(string[])

