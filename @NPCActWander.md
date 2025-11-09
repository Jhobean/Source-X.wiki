# @NPCActWander

## Description
X branch only. This trigger is called each step an NPC does while wandering.

Fires on:
* [NPCs](Characters#NPCs.md)


## References
The following object references are explicitly available for this trigger:

{| border="1" cellspacing="4" cellpadding="4"
| **Name** || **Description**
|-
| [I](I.md) || The [NPC](Characters#NPCs.md) performing the action.
|-
| [SRC](SRC.md) || The [NPC](Characters#NPCs.md) performing the action.
|}


## Arguments
The following arguments are set for this trigger. If an argument is marked as "In" then a value will be passed in to the trigger, if an argument is marked as "Out" then it can be set to a value to affect Sphere's behaviour:


{| border="1" cellspacing="4" cellpadding="4"
| **Argument** || **In/Out** || **Description**
|-
| ARGN1 || IO || 0 if it will continue to wander, 1 if randomly deciding to stop, 2 if deciding to stop because
	after looking around it found something interesting.
|-
| ARGN2 || IO || 1 if it's returning to home, 0 otherwise.
|}

## Return Values
The following return values are explicitly defined for this trigger:

{| border="1" cellspacing="4" cellpadding="4"
| **Return Value** || **Description**
|-
| 1 || stops decisions for this step, so it will not return to home, do another step or stop wandering (again, for this step).
|}






[Category: Reference Compendium](Category:_Reference_Compendium.md)
[Category: Triggers](Category:_Triggers.md)
[Category: Characters](Category:_Characters.md)
[Category: NPCS](Category:_NPCS.md)