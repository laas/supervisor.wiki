# Plan Maintainer

## Overview
The Plan Maintainer module is in charge of monitoring the execution of the Shared Plan based on the current world state and current and past actions. It publishes the list of actions from the Shared Plan which need to be performed at a given moment and the list of actions from the Shared Plan which need to be done later. It also checks the consistency of the plan and reports to the Plan Elaboration module in case of failure or unexpected situations.
[[images/PlanMaintainer.png]]

## Services and topics

### Provided services

* _plan_maintainer/stop_: to use whenever the plan needs to be stopped ([std_srvs/Trigger](http://docs.ros.org/jade/api/std_srvs/html/srv/Trigger.html))

### Published topics
* _/plan_maintainer/actions_todo_: actions of the current plan to be performed now ([supervisor_msgs/ActionsList](https://github.com/laas/supervisor/wiki/supervisor_msgs#message))
* _/plan_maintainer/planned_actions_: actions of the current plan to be performed later ([supervisor_msgs/ActionsList](https://github.com/laas/supervisor/wiki/supervisor_msgs#message))

### Subscribed topics
* _/plan_elaboration/plan_: current plan ([supervisor_msgs/SharedPlan](https://github.com/laas/supervisor/wiki/supervisor_msgs#message))
* _/action_executor/current_robot_action_: current robot action ([supervisor_msgs/Action](https://github.com/laas/supervisor/wiki/supervisor_msgs#message))
* _/mental_states/previous_actions_: previous executed actions ([supervisor_msgs/ActionsList](https://github.com/laas/supervisor/wiki/supervisor_msgs#message))
