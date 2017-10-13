# Data Manager

## Overview
This node allows to concatenate all data usefull to supervision and publish them in appropriate topics.
This concerns data which can come from several modules and which are:
* The list of actions to do
* The list of previous actions

For each data, the node can:
* concatenate data from several topics (topics name in param)
* add a data to a list (must be published on /data_manager/add_data/<data_name>)
* remove a data to a list (must be published on /data_manager/rm_data/<data_name>)

## Services and topics

### Published topics
* _/supervisor/actions_todo_: list of actions todo for all agents  ([supervisor_msgs/ActionsList](https://github.com/laas/supervisor/wiki/supervisor_msgs#message))
* _/supervisor/previous_actions_: previous actions of all agents  ([supervisor_msgs/ActionsList](https://github.com/laas/supervisor/wiki/supervisor_msgs#message))

### Subscribed topics
* topics name in param (supervisor_msgs/ActionsList)
* _/data_manager/add_data/<data_name>_: add a data to a topic (supervisor_msgs/ActionsList)(https://github.com/laas/supervisor/wiki/supervisor_msgs#message))
* _/data_manager/rm_data/<data_name>_: remove a data to a topic (supervisor_msgs/ActionsList)(https://github.com/laas/supervisor/wiki/supervisor_msgs#message))

## Parameters

* _actions_todo_topics_: list of topics to concatanate for the actions todo list (string[])
* _previous_actions_topics_: list of topics to concatanate for the previous actions list (string[])

