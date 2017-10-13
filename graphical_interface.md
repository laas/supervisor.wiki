# Plan Elaboration

## Graphical Interface
This module brings a graphical interface to the supervisor 

## Tabs
The following tabs are available and can be activated/desactivated through parameters
* _Goals management_: this tab allows to manage the current goals of the robot (add new, cancel)
* _Database management_: this tab allows to manage the TOASTER database (add/rm/print a fact, print tables, reset the DB)
* _Robot actions management_: this tab allows to ask the robot execute an action. It also allows to stop the current action and manage attachements.
* _Humans actions management_: this tab allows to simulate actions from a human. It also allows to manage attachements of the humans
* _Dialogue management_: this tab allows to manage the dialogue node (say a sentence, simulate a human entry, answer a yes/no question).


## Services and topics

### Provided services

### Published topics
* _/graphical_interface/boolAnswer_: answer from the interface to a yes/no question ([std_msgs/Bool](http://docs.ros.org/api/std_msgs/html/msg/Bool.html))

## Parameters

* _goalTab_: allows to activate or desactivate the goal management tab (bool)
* _databaseTab_: allows to activate or desactivate the database management tab (bool)
* _actionTab_: allows to activate or desactivate the action management tab (bool)
* _humanTab_: allows to activate or desactivate the human actions management tab (bool)
* _dialogueTab_: allows to activate or desactivate the dialogue management tab (bool)
* _possibleActions_: possible actions to execute via the interface (string[])
* _moveToPositions_: possible positions for the move to action to propose in the interface (string[])
