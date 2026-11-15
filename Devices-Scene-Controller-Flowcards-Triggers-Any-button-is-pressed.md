[Home](Home) / [Devices](Devices) / [Scene Controller](Devices-Scene-Controller) / [Flowcards](Devices-Scene-Controller-Flowcards) / [Triggers](Devices-Scene-Controller-Flowcards-Triggers)

# Any button is pressed

**Type:** trigger
**Device:** [Scene Controller](Devices-Scene-Controller)

Runs on any button and makes the button number and press type available as tokens.

## Behavior

The Button token is 1-7. The Press token is the string single or double. Duplicate radio frames within one second are ignored.

## Arguments

| Argument | Type and allowed values |
| --- | --- |
| **device** (device) | Select one paired Scene Controller device. |

Every card is tied to a device of this type. Choose the paired device in the Device field.

## Output tokens

| Token | Type | Example |
| --- | --- |
| **Button** (button) | number | 1 |
| **Press (single/double)** (press) | string | single |

## Example

Use the Button and Press tokens in a notification, or pass them to a later Flow step.

## Related pages

* [Scene Controller Flowcards](Devices-Scene-Controller-Flowcards)
* [All Scene Controller Triggers](Devices-Scene-Controller-Flowcards-Triggers)
* [All Flow cards](Flows)
