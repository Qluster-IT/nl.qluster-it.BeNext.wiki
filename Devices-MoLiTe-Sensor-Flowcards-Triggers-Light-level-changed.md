[Home](Home) / [Devices](Devices) / [MoLiTe Sensor](Devices-MoLiTe-Sensor) / [Flowcards](Devices-MoLiTe-Sensor-Flowcards) / [Triggers](Devices-MoLiTe-Sensor-Flowcards-Triggers)

# The light level changed

**Type:** trigger
**Device:** [MoLiTe Sensor](Devices-MoLiTe-Sensor)

Runs when the sensor reports a different light-level percentage.

## Behavior

This card runs for each reported light-level change. The sensor measures in 10% steps when it wakes; it does not report lux continuously. The Light level (%) output token contains the new reading.

## Arguments

| Argument | Type and allowed values |
| --- | --- |
| **device** (device) | Select one paired MoLiTe Sensor device. |

Every card is tied to a device of this type. Choose the paired device in the Device field.

## Output tokens

| Token | Type | Example |
| --- | --- |
| **Light level (%)** (light_level) | number | 30 |

## Example

Use this card to send a Homey notification with the Light level (%) token whenever a new reading arrives.

## Related pages

* [MoLiTe Sensor Flowcards](Devices-MoLiTe-Sensor-Flowcards)
* [All MoLiTe Sensor Triggers](Devices-MoLiTe-Sensor-Flowcards-Triggers)
* [All Flow cards](Flows)
