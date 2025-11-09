# @AfterClick

## Description
This trigger fires when an object is clicked, just before the overhead message is displayed to the client.


Fires on:
* [[Characters]]
* [[Items]]


## References
The following object references are explicitly available for this trigger:

| **Name** | **Description** |
| - |
| [[I]] | The [[Characters]] or [[Items]] being clicked. |
| - |
| [[SRC]] | The [[Characters]] doing the clicking. |


## Arguments
The following arguments are set for this trigger. If an argument is marked as "In" then a value will be passed in to the trigger, if an argument is marked as "Out" then it can be set to a value to affect Sphere's behaviour:

| **Argument** | **In/Out** | **Description** |
| - |
| LOCAL.CLICKMSGHUE | IO | The colour of the message. |
| - |
| LOCAL.CLICKMSGTEXT | IO | The message to display. |


## Return Values
The following return values are explicitly defined for this trigger:

| **Return Value** | **Description** |
| - |
| 1 | Prevents the message from being displayed. |


[[Category:_Reference_Compendium]]
[[Category:_Triggers]]