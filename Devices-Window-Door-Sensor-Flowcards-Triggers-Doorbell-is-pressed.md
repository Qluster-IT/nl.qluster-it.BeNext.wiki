[Home](Home) / [Devices](Devices) / [Window/Door Sensor](Devices-Window-Door-Sensor) / [Flowcards](Devices-Window-Door-Sensor-Flowcards) / [Triggers](Devices-Window-Door-Sensor-Flowcards-Triggers)

# Doorbell is pressed

**Type:** trigger
**Device:** [Window/Door Sensor](Devices-Window-Door-Sensor)

Runs when the configured external contact is detected as pressed.

## Behavior

The external contact is separate from the main door/window contact. Normally open is the default, so closing the external contact counts as pressed. The driver filters contact bounce and repeated reports.

## Arguments

| Argument | Type and allowed values |
| --- | --- |
| **device** (device) | Select one paired Window/Door Sensor device. |

Every card is tied to a device of this type. Choose the paired device in the Device field.

## Output tokens

This card provides no output tokens.

## Example

Connect it to a Homey action that plays a chime or sends a notification.

## Related pages

* [Window/Door Sensor Flowcards](Devices-Window-Door-Sensor-Flowcards)
* [All Window/Door Sensor Triggers](Devices-Window-Door-Sensor-Flowcards-Triggers)
* [All Flow cards](Flows)
