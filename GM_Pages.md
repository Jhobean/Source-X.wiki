# GM Pages

{{Languages|GM_Pages}}

__FORCETOC__
When a client submits a GM page, these pages can be accessed through scripts using the *GMPAGE.n* reference from the [server](Server.md) object. The following table details the various properties of GM pages in SphereServer:


## Properties and Functions
Here is a list of all GM page properties and functions. If a function is marked as readable then it can return a value when used as <KEY>. Click on the name for more detailed information such as usage and examples.

{| border="1" cellspacing="4" cellpadding="4"
| **Name** || **Read/Write** || **Description**
|-
| [ACCOUNT](ACCOUNT.md) || R || Gets the name of the account that sent the page.
|-
| [HANDLED](HANDLED.md) || R || Gets the [UID](UID.md) of the character currently handling the page.
|-
| [P](P.md) || RW || Gets or sets the location that the page was sent from.
|-
| [REASON](REASON.md) || RW || Gets or sets the reason for the page.
|-
| [STATUS](STATUS.md) || R || Gets the status of the page sender (OFFLINE, LOGIN or character name).
|-
| [TIME](TIME.md) || RW || Gets the time since the page was originally sent in seconds.
|}

[Category: Reference Compendium](Category:_Reference_Compendium.md)
[Category: Objects](Category:_Objects.md)