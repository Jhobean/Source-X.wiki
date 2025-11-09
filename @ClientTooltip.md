# @ClientTooltip

## Description
This trigger fires when tooltips are about to be sent to a client. the [ADDCLILOC](ADDCLILOC.md) function can be called on the [SRC](SRC.md) object to send custom tooltips to the client.


Fires on:
* [Characters](Characters.md)
* [Items](Items.md)


## References
The following object references are explicitly available for this trigger:

{| border="1" cellspacing="4" cellpadding="4"
| **Name** || **Description**
|-
| [I](I.md) || The [character](Characters.md) or [item](Items.md) whose tooltips are to be sent.
|-
| [SRC](SRC.md) || The [client](Characters#Clients.md) who is receiving tooltips.
|}


## Arguments
The following arguments are set for this trigger. If an argument is marked as "In" then a value will be passed in to the trigger, if an argument is marked as "Out" then it can be set to a value to affect Sphere's behaviour:


*No arguments are set for this trigger.*


## Return Values
The following return values are explicitly defined for this trigger:

{| border="1" cellspacing="4" cellpadding="4"
| **Return Value** || **Description**
|-
| 1 || Prevents Sphere from sending its own tooltips.
|}


[Category: Reference Compendium](Category:_Reference_Compendium.md)
[Category: Triggers](Category:_Triggers.md)
[Category: Characters](Category:_Characters.md)
[Category: Items](Category:_Items.md)