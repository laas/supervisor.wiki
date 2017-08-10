# SUPERVISOR_MSGS

This module contains the definition of all messages, services and actions used by the supervisor.

## Action

**ActionExecutor.action:**
- Goal:
    - action: action to execute ([Action](https://github.com/laas/supervisor/wiki/supervisor_msgs#message))
- Result:
    - report: success of the execution (bool)
    - shouldRetractRight: does the robot moves the right arm from the rest position (bool)
    - shouldRetractLeft: does the robot moves the left arm from the rest position (bool)
    - state: if failure, state of the failure (string: PREC, PLAN, EXEC or POST)
- Feedback:
    - state:: state of the action execution (string: PREC, PLAN, EXEC or POST)


## Services

## Message