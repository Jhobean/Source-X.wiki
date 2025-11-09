# @ItemTargOn Char

## Description
This trigger fires when a player targets a character with an item.


Fires on:
* [Characters](Characters.md)


## References
The following object references are explicitly available for this trigger:

{| border="1" cellspacing="4" cellpadding="4"
| **Name** || **Description**
|-
| [ACT](ACT.md) || The [item](Items.md) that the target cursor originated from.
|-
| [ARGO](ARGO.md) || The [character](Characters.md) that was targeted.
|-
| [I](I.md) || The [player](Characters#Players.md) targeting a character.
|}


## Arguments
The following arguments are set for this trigger. If an argument is marked as "In" then a value will be passed in to the trigger, if an argument is marked as "Out" then it can be set to a value to affect Sphere's behaviour:


*No arguments are set for this trigger.*


## Return Values
The following return values are explicitly defined for this trigger:

{| border="1" cellspacing="4" cellpadding="4"
| **Return Value** || **Description**
|-
| 1 || Prevents Sphere from processing the default target behaviour.
|}


[Category: Reference Compendium](Category:_Reference_Compendium.md)
[Category: Triggers](Category:_Triggers.md)