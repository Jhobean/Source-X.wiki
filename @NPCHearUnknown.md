# @NPCHearUnknown

## Description
This trigger fires when an NPC hears something that they don't understand. This means that the speech was not a command, nor was it handled by a speech trigger.


Fires on:
* [NPCs](Characters#NPCs.md)


## References
The following object references are explicitly available for this trigger:

{| border="1" cellspacing="4" cellpadding="4"
| **Name** || **Description**
|-
| [I](I.md) || The [NPC](Characters#NPCs.md) being spoken to.
|-
| [SRC](SRC.md) || The [character](Characters.md) doing the speaking.
|}


## Arguments
The following arguments are set for this trigger. If an argument is marked as "In" then a value will be passed in to the trigger, if an argument is marked as "Out" then it can be set to a value to affect Sphere's behaviour:


*No arguments are set for this trigger.*


## Return Values
The following return values are explicitly defined for this trigger:

{| border="1" cellspacing="4" cellpadding="4"
| **Return Value** || **Description**
|-
| 1 || Prevents the NPC from considering to end the conversation.
|}




[Category: Reference Compendium](Category:_Reference_Compendium.md)
[Category: Triggers](Category:_Triggers.md)
[Category: Characters](Category:_Characters.md)
[Category: NPCS](Category:_NPCS.md)