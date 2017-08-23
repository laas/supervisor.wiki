# Mental State Manager

## Overview

The Mental State Manager estimates the humans mental states concerning the current goal and Shared Plan. It bases its reasoning on all data published by the other supervisor modules and on the world states from all agents point of view given by [TOASTER](https://github.com/laas/toaster). 

[[images/MSManager.png]]

## Topics

### Published topics
* _/mental_states/mental_states_: mental states of the humans ([supervisor_msgs/MentalStatesList](https://github.com/laas/supervisor/wiki/supervisor_msgs#message))
* _/mental_states/previous_actions_: list of all previous actions. This list is the same as the one published by the data manager but is updated only after the module processed information in it in order not to have synchrinisation problems in the other modules. ([supervisor_msgs/ActionsList](https://github.com/laas/supervisor/wiki/supervisor_msgs#message))

### Subscribed topics
* _/database_manager/tables_: knowledge concerning the world state for all agents ([toaster_msgs/DatabaseTables](https://github.com/laas/toaster))
* _/goal_manager/goalsList_: list of goals. ([supervisor_msgs/GoalsList](https://github.com/laas/supervisor/wiki/supervisor_msgs#message))
* _/supervisor/previous_actions_: list of previous actions. ([supervisor_msgs/ActionsList](https://github.com/laas/supervisor/wiki/supervisor_msgs#message))
* _/plan_elaboration/plan_: current Shared Plan. ([supervisor_msgs/SharedPlan](https://github.com/laas/supervisor/wiki/supervisor_msgs#message))
* _/action_executor/current_robot_action_: current action of the robot ([supervisor_msgs/Action](https://github.com/laas/supervisor/wiki/supervisor_msgs#message))
* _/dialogue_node/infoGiven_: information given by the robot ([supervisor_msgs/InfoGiven](https://github.com/laas/supervisor/wiki/supervisor_msgs#message))

## Parameters

* _nonObservableFacts_: list of the facts which are non observable (string[])
