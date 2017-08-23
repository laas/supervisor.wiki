# Goal Manager

## Overview

The Goal Manager allows the robot to select and prioritize goals. It maintains a priority list of goals to perform. This list is updated with _insert_ or _abort_. The chosen goal is published in order for the Plan Elaboration module to compute a Shared Plan to satisfy it.

This module is, for now, really basic. An interesting extension would be to integrate data coming from an intention recognition module concerning humans activities. This will allow the robot to choose if it should proactively offer its help based on this data and the goal orders it received. 

[[images/GoalManager.png]]

## Services and topics

### Provided services

* _goal_manager/new_goal_: allows to add a new goal to execute ([supervisor_msgs/String](https://github.com/laas/supervisor/wiki/supervisor_msgs#services))
* _goal_manager/cancel_goal_: allows to cancel goal to execute or in execution ([supervisor_msgs/String](https://github.com/laas/supervisor/wiki/supervisor_msgs#services))
* _goal_manager/end_goal_: to use whenever the current goal is over ([supervisor_msgs/String](https://github.com/laas/supervisor/wiki/supervisor_msgs#services))

### Published topics
* _/goal_manager/goalsList_: current goal and list of the pending goals ([supervisor_msgs/GoalsList](https://github.com/laas/supervisor/wiki/supervisor_msgs#message))

## Parameters

* _goals/names_: list of goals known by the supervisor (string[])
* _goals/"goal"_actors_: actors of the goal "goal" (string[])
* _goals/"goal"_objective_: objectives of the goal "goal" in the form of a list of facts (string[])
