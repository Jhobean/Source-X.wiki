# @UserVirtueInvoke

## Description
This trigger fires when a player attempts to invoke a virtue by using a macro.


Fires on:
* [Players](Characters#Players.md)


## References
The following object references are explicitly available for this trigger:

{| border="1" cellspacing="4" cellpadding="4"
| **Name** || **Description**
|-
| [ARGO](ARGO.md) || The [player](Characters#Players.md) invoking the virtue.
|-
| [I](I.md) || The [player](Characters#Players.md) invoking the virtue.
|-
| [SRC](SRC.md) || The [player](Characters#Players.md) invoking the virtue.
|}


## Arguments
The following arguments are set for this trigger. If an argument is marked as "In" then a value will be passed in to the trigger, if an argument is marked as "Out" then it can be set to a value to affect Sphere's behaviour:

{| border="1" cellspacing="4" cellpadding="4"
| **Argument** || **In/Out** || **Description**
|-
| ARGN1 || I || The virtue being invoked. Known values are:
{| cellpadding="2"
| **Value** || **Description**
|-
| 1 || Honor
|-
| 2 || Sacrifice
|-
| 3 || Valor
|}
|}


## Return Values
The following return values are explicitly defined for this trigger:


*No return values are handled for this trigger.*


[Category: Reference Compendium](Category:_Reference_Compendium.md)
[Category: Triggers](Category:_Triggers.md)
[Category: Characters](Category:_Characters.md)
[Category: Players](Category:_Players.md)