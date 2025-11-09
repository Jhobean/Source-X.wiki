# @SpellSuccess

## Description
This trigger fires when a character successfully casts a spell.


Fires on:
* [Characters](Characters.md)


## References
The following object references are explicitly available for this trigger:

{| border="1" cellspacing="4" cellpadding="4"
| **Name** || **Description**
|-
| [ARGO](ARGO.md) || The source of the spell. Could be the [item](Items.md) used to cast the spell (e.g. a wand or scroll) or the [character](Characters.md) casting the spell.
|-
| [I](I.md) || The [character](Characters.md) casting the spell.
|-
| [SRC](SRC.md) || The [character](Characters.md) casting the spell.
|-
| [ACT](ACT.md) || The target of the spell, if any.
|}

## Arguments
The following arguments are set for this trigger. If an argument is marked as "In" then a value will be passed in to the trigger, if an argument is marked as "Out" then it can be set to a value to affect Sphere's behaviour:

{| border="1" cellspacing="4" cellpadding="4"
| **Argument** || **In/Out** || **Description**
|-
| ARGN1 || I || The spell that was cast.
|-
| ARGN2 || IO || The strength of the spell.
|-
| LOCAL.CREATEOBJECT1 || O || For field spells, overrides the item [BASEID](BASEID.md) to use for the east-west direction.

For summon spells, overrides the character [BASEID](BASEID.md) to summon.
|-
| LOCAL.CREATEOBJECT2 || O || For field spells, overrides the item [BASEID](BASEID.md) to use for the north-south direction.
|-
| LOCAL.FIELDGAUGE || O || For field spells, overrides the default gauge of the field (1).
|-
| LOCAL.FIELDWIDTH || O || For field spells, overrides the default width of the field (7).
|-
| LOCAL.EFFECTCOLOR ||O || For field spells, overrides the color of the fields.
|}

## Return Values
The following return values are explicitly defined for this trigger:

{| border="1" cellspacing="4" cellpadding="4"
| **Return Value** || **Description**
|-
| 1 || Aborts casting the spell.
|}


[Category: Reference Compendium](Category:_Reference_Compendium.md)
[Category: Triggers](Category:_Triggers.md)