# Launchs

## Overview
This modules contains all launch files and scripts useful to use the supervisor as well as some generic parameter files.

## Launch files

* _GTP.launch_: allows to launch GTP and the corresponding move3d modules
* _HATP.launch_: allows to launch HATP
* _Simu.launch_: allows to launch the PR2 simulation
* _Supervisor.launch_: allows to launch the supervisor
* _Toaster.launch_: allows to launch TOASTER

## Parameters

* **Entities.yaml**:
    * _agents_: list of all agents (string[])
    * _objects_: list of all manipulable objects (string[])
    * _supports_: list of all supports (string[])
    * _containers_: list of all containers (string[])
    * _objectsHeight/top/"objectName"_: size of the object "objectName" between its center and its top (double)
    * _objectsHeight/bottom/"objectName"_: size of the object "objectName" between its center and its bottom (double)
    * _highLevelName/"highLevelObjectName": possible refinements for the high level object "highLevelObjectName" (string[])
* **General.yaml**:
    * _waitActionServer_: time to wait for an action server (double)
    * _simu_: true if working in simulation (bool)
    * _robot/name_: name of the robot to work with (string)
    * _robot/hand/right_: name of the right hand joint of the robot (string)
    * _robot/hand/left_: name of the left hand joint of the robot (string)
    * _robot/griperJoint/right_: name of the right gripper joint of the robot (string)
    * _robot/griperJoint/left_: name of the left gripper joint of the robot (string)
    * _AgentX_: name used for the X agent (string)
    * _Omni_: name used for the X agent (string)
    * _mainPartner_: name of the main partner of the robot  (string)
* **HighLevelActions.yaml**:
    * _names_: name of the possible actions to execute (string[])
    * _action_param_: high level parameters of the action action (string[])
    * _action_actors_: high level actors of the action action (string[])
    * _action_prec_: high level preconditions of the action action (string[])
    * _action_effects_: high level effects of the action action (string[])

## Scripts

* _blocks.sh_: init script for the building blocks scenario
* _init_set_up_blocks.sh_: script for replace objects for the building blocks scenario
* _scan.sh_: init script for the scan scenario
* _reset_scan.sh_: init script for replace objects for the scan scenario
