# @ItemEquip

## Description
This trigger fires when a character equips an item.


Fires on:
* [Characters](Characters.md)


## References
The following object references are explicitly available for this trigger:

{| border="1" cellspacing="4" cellpadding="4"
| **Name** || **Description**
|-
| [ACT](ACT.md) || The [item](Items.md) being equipped.
|-
| [I](I.md) || The [character](Characters.md) equipping the item.
|}


## Arguments
The following arguments are set for this trigger. If an argument is marked as "In" then a value will be passed in to the trigger, if an argument is marked as "Out" then it can be set to a value to affect Sphere's behaviour:


*No arguments are set for this trigger.*


## Return Values
The following return values are explicitly defined for this trigger:

{| border="1" cellspacing="4" cellpadding="4"
| **Return Value** || **Description**
|-
| 1 || Treats the item as failed to equip.<br />**Note:** This trigger is not reliable for blocking the equipping of an item. Use the [@EquipTest](@EquipTest.md) trigger instead which is designed for blocking the equip action.
|}

Hint: As an example, use "cont=(<findlayer(21).uid>)" to put an item pack into the backpack if you wish to block the equip action

[Category: Reference Compendium](Category:_Reference_Compendium.md)
[Category: Triggers](Category:_Triggers.md)