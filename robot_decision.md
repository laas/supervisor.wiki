# Robot Decision module

## Overview
The Robot Decision module allows the robot to decide which action to execute and which information to give. Its decisions are based on the lists of current, planned and to execute actions as well as on the humans mental states. 

[[images/RobotDecision.png]]

## Services and topics

### Provided services

* _robot_decision/stop_: to use whenever the current action needs to be stopped ([std_srvs/Trigger](http://docs.ros.org/jade/api/std_srvs/html/srv/Trigger.html))

### Subscribed topics
* _/supervisor/actions_todo_: actions to be performed by all agents according to the current plan ([supervisor_msgs/ActionsList](https://github.com/laas/supervisor/wiki/supervisor_msgs#message))
* _/mental_states/mental_states_: mental states of the other agents ([supervisor_msgs/MentalStatesList](https://github.com/laas/supervisor/wiki/supervisor_msgs#message))
* _/goal_manager/goalsList_: list of the current goals of the robot ([supervisor_msgs/GoalsList](https://github.com/laas/supervisor/wiki/supervisor_msgs#message))
* _/area_manager/factList_: list of facts coming from the area manager of TOASTER ([toaster_msgs/FactsList](https://github.com/laas/toaster))
* _/plan_elaboration/plan_: current plan of the robot ([supervisor_msgs/SharedPlan](https://github.com/laas/supervisor/wiki/supervisor_msgs#message))
* _/mental_states/previous_actions_: previous actions performed by all agents ([supervisor_msgs/ActionsList](https://github.com/laas/supervisor/wiki/supervisor_msgs#message))

## Parameters

* _mode_: choice of the mode to take decisions whenever an action is feasible by several agents (string: negotiation or adaptation)
* _timeAdaptation_: time to wait in sec in the adapatation mode (double)
* _timeWaitHuman_: time to wait in sec for a human action (double)
* _areaInform_: name of the TOASTER area where the robot can give information to the human (string)(string[])

