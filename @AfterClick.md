# @AfterClick

## Description
This trigger fires when an object is clicked, just before the overhead message is displayed to the client.


Fires on:
* [Characters](Characters.md)
* [Items](Items.md)


## References
The following object references are explicitly available for this trigger:

{| border="1" cellspacing="4" cellpadding="4"
| **Name** || **Description**
|-
| [I](I.md) || The [character](Characters.md) or [item](Items.md) being clicked.
|-
| [SRC](SRC.md) || The [character](Characters.md) doing the clicking.
|}


## Arguments
The following arguments are set for this trigger. If an argument is marked as "In" then a value will be passed in to the trigger, if an argument is marked as "Out" then it can be set to a value to affect Sphere's behaviour:

{| border="1" cellspacing="4" cellpadding="4"
| **Argument** || **In/Out** || **Description**
|-
| LOCAL.CLICKMSGHUE || IO || The colour of the message.
|-
| LOCAL.CLICKMSGTEXT || IO || The message to display.
|}


## Return Values
The following return values are explicitly defined for this trigger:

{| border="1" cellspacing="4" cellpadding="4"
| **Return Value** || **Description**
|-
| 1 || Prevents the message from being displayed.
|}


[Category: Reference Compendium](Category:_Reference_Compendium.md)
[Category: Triggers](Category:_Triggers.md)