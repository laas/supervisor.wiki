# Dialogue Node

## Overview

The Dialogue Node is a basic module meant to deal with the lack of a more serious one to manage dialogue. It allows to verbalize basic information.

## Information which can be verbalized

This node allows to:
* Give information on:
   * A fact: the robot can verbalize the fact that a fact is true or false (e.g. "The cube is on the table" or "I can not reach the bottle")
   * An action: the robot can communicate about the state of an action (DONE: "I picked the cube", FAILED: "I failed to pick the cube", NOT_PERFORMED: "I did not pick the cube", WILL: "I will pick the cube" or SHOULD: "You should pick the cube").
   * A plan: the robot can either share a plan (for now just inform that the plan is displayed on a screen), inform that the plan is DONE or that the plan FAILED.
   * A goal: the robot can inform about the goal it is currently performing
* Ask about:
   * A fact: the robot can ask if a fact is true or false
   * An action: 
      * CAN: the robot can ask to a human to perform an action (e.g. "Can you pick the cube please?")
      * WANT: the robot can ask to a human if he wants to perform an action (e.g. "Do you want to pick the cube?")
* Verbalize a given sentence

## Services and topics

### Provided services

* _dialogue_node/say_: allows to verbalize a sentence ([supervisor_msgs/String](https://github.com/laas/supervisor/wiki/supervisor_msgs#services))
* _dialogue_node/give_info_: allows to give an information as described in the previous section ([supervisor_msgs/GiveInfo](https://github.com/laas/supervisor/wiki/supervisor_msgs#services))
* _dialogue_node/ask_: allows to ask a question as described in the previous section ([supervisor_msgs/Ask](https://github.com/laas/supervisor/wiki/supervisor_msgs#services))

### Published topics
* _/dialogue_node/infoGiven_: information given by the robot ([supervisor_msgs/InfoGiven](https://github.com/laas/supervisor/wiki/supervisor_msgs#message))
* _/dialogue_node/isSpeakings_: true if the robot is currently speaking ([std_msgs/Bool](http://docs.ros.org/api/std_msgs/html/msg/Bool.html)).

## Parameters

* _shouldSpeak_: true if the robot should verbalized what it says (bool)
* _acapelaVoice_: name of the voice to use for acapela (string)
* _acapelaVoiceFrench_: name of the french voice to use for acapela (string)
* _timeWaitAnswer_: time to wait an answer from the human in sec (double)
* _french_: true if the robot should speak french, false for english (bool)
* _entitiesTranslation/"entity"_: how to verbalize the name of an entity (string)
* _entitiesTranslationFrench/"entity"_: how to verbalize in french the name of an entity (string)
* _properties/translationTrue/"property"_: how to verbalize the fact that a property is true (string)
* _properties/translationTrueFrench/"property"_: how to verbalize in french the fact that a property is true (string)
* _properties/translationFalse/"property"_: how to verbalize the fact that a property is false (string)
* _properties/translationFalseFrench/"property"_: how to verbalize in french the fact that a property is false (string)
* _properties/translationAsk/"property"_: how to verbalize a property in a question (string)
* _properties/translationAskFrench/"property"_: how to verbalize in french a property in a question (string)
* _properties/isReverse/"property"_: if true, the subject and the target should be inverse when the robot verbalize a fact with this property (bool)

## Acapela dependency

To verbalize sentences in the robot, the Dialogue node is dependent of [Acapela](https://wiki.laas.fr/robots/OpenRobots/ModulesGuide/AcapelaModule). However, as acapela can not be installed in simulation, it is possible to remove this dependency by commenting this line at the end of the CMakeList.txt:

`add_definitions("-DACAPELA")`