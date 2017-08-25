# Plan Elaboration

## Overview
Once a goal received from the Goal Manager, the Plan Elaboration module is in charge of finding a Shared Plan to perform it. To do so, the module is able to call [HATP](https://www.openrobots.org/wiki/HATP) to compute a plan. 

[[images/PlanElaboration.png]]

## Domains

For some goal, the computation of a plan by HATP requires the computation of some specific facts by the supervisor. To deal with it, this node contains a system of domains. If you want to integrate a new goal which requires the computation of some specific facts, you should create a new class which inherit from the one in virtual_domain.h. Some examples of how to do it are already implemented and can be found in the "Domains" folder. If there is no need of fact computation for a new goal the node will deal with it thanks to the default domain.

## Services and topics

### Provided services

* _plan_elaboration/end_plan_: to use whenever the current plan is broken ([supervisor_msgs/EndPlan](https://github.com/laas/supervisor/wiki/supervisor_msgs#services))

### Published topics
* _/plan_elaboration/plan_: current plan of the robot ([supervisor_msgs/SharedPlan](https://github.com/laas/supervisor/wiki/supervisor_msgs#message))

### Subscribed topics
* _/goal_manager/goalsList_: current goal and list of the pending goals ([supervisor_msgs/GoalsList](https://github.com/laas/supervisor/wiki/supervisor_msgs#message))

## Parameters

* _Agents_: list of the agents considered for planning (string[])
* _nbMaxTry_: nb max of time the node tries to get a plan if HATP failure (int)
* _toIgnoreFactsForXAgent_: list of fact properties to ignore for planning (string[])
* _HATP_actions/"HATPActionName"_: action of the supervisor corresponding the the action "HATPActionName" in HATP (string)
* _domains/"domain"/facts_: fact properties to consider for planning for the domain "domain" (string[])
* _domains/"domain"/method_: HATP method to call for planning for the domain "domain" (string)
* _domains/"domain"/params_: parameters of the HATP method to call  for planning for the domain "domain"(string[])

