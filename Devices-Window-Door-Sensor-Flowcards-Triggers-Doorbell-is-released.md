[Home](Home) / [Devices](Devices) / [Window/Door Sensor](Devices-Window-Door-Sensor) / [Flowcards](Devices-Window-Door-Sensor-Flowcards) / [Triggers](Devices-Window-Door-Sensor-Flowcards-Triggers)

# Doorbell is released

**Type:** trigger
**Device:** [Window/Door Sensor](Devices-Window-Door-Sensor)

Runs when the configured external contact is released.

## Behavior

The driver waits until at least three seconds after a press before sending the released event. This gives a short press time to run the pressed Flow before the release Flow. Contact bounce and repeated reports are filtered.

## Arguments

| Argument | Type and allowed values |
| --- | --- |
| **device** (device) | Select one paired Window/Door Sensor device. |

Every card is tied to a device of this type. Choose the paired device in the Device field.

## Output tokens

This card provides no output tokens.

## Example

Use it for a second action after someone releases the external doorbell contact.

## Related pages

* [Window/Door Sensor Flowcards](Devices-Window-Door-Sensor-Flowcards)
* [All Window/Door Sensor Triggers](Devices-Window-Door-Sensor-Flowcards-Triggers)
* [All Flow cards](Flows)
