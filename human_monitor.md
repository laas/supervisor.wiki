# Human Monitor

## Overview

The Human Monitor module allows to interpret the current world state which contains humans activity information in order to recognize basic humans actions like Pick or Place. This module is, for now, really basic as it is based mainly on distances between humans and objects. However, there is room for improvements by taking into account the context (e.g. the action the agent is supposed to perform) during action recognition or using probabilistic models. 

[[images/HumanMonitor.png]]

## Recognize Actions

For now the module can regognize the actions of the type:
* Pick
* Place
* Drop

## Services and topics

### Provided services

* _human_monitor/human_action_simu_: allows to simulate an action performed by a human ([supervisor_msgs/HumanAction](https://github.com/laas/supervisor/wiki/supervisor_msgs#services))

### Published topics
* _/human_monitor/current_humans_action_: actions currently performed by the humans ([supervisor_msgs/ActionsList](https://github.com/laas/supervisor/wiki/supervisor_msgs#message))
* _/data_manager/add_data/previous_actions_: add an action which has been performed by a human ([supervisor_msgs/ActionsList](https://github.com/laas/supervisor/wiki/supervisor_msgs#message))

## Parameters

* _shouldDetect_: true if the detection of actions should be activated (bool)
* _rightHand_: name of the joint of the human right hand (string)
* _threshold/pick_: distance to objects considered for the detection of pick actions (double)
* _threshold/place_: distance to objects considered for the detection of place actions (double)
* _threshold/drop_: distance to objects considered for the detection of drop actions (double)
* _threshold/disengage_: distance to objects considered to be disengaged from a previous action (double)
* _replacementSupport/"support"_: name of another support which will replace the original support after the detection of a place action on it (string)
