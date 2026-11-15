[Home](Home) / [Devices](Devices) / [Scene Controller](Devices-Scene-Controller) / [Flowcards](Devices-Scene-Controller-Flowcards) / [Triggers](Devices-Scene-Controller-Flowcards-Triggers)

# A button is pressed

**Type:** trigger
**Device:** [Scene Controller](Devices-Scene-Controller)

Runs for one selected button and press type.

## Behavior

Choose one of buttons 1-7 and either pressed once or pressed twice. The driver converts the device scene number into that button/press pair and suppresses duplicate radio frames for one second. This card has no output tokens.

## Arguments

| Argument | Type and allowed values |
| --- | --- |
| **device** (device) | Select one paired Scene Controller device. |
| **Button** (button) | dropdown: 1 = 1; 2 = 2; 3 = 3; 4 = 4; 5 = 5; 6 = 6; 7 = 7 |
| **Press** (press) | dropdown: single = pressed once; double = pressed twice |

Every card is tied to a device of this type. Choose the paired device in the Device field.

## Output tokens

This card provides no output tokens.

## Example

Choose button 1 and pressed twice to run an action only for a double press on button 1.

## Related pages

* [Scene Controller Flowcards](Devices-Scene-Controller-Flowcards)
* [All Scene Controller Triggers](Devices-Scene-Controller-Flowcards-Triggers)
* [All Flow cards](Flows)
