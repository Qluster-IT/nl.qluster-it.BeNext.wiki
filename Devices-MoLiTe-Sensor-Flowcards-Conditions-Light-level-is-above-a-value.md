[Home](Home) / [Devices](Devices) / [MoLiTe Sensor](Devices-MoLiTe-Sensor) / [Flowcards](Devices-MoLiTe-Sensor-Flowcards) / [Conditions](Devices-MoLiTe-Sensor-Flowcards-Conditions)

# The light level is above a value

**Type:** condition
**Device:** [MoLiTe Sensor](Devices-MoLiTe-Sensor)

Checks whether the current light percentage is strictly greater than the selected level.

## Behavior

The condition reads the device's current light_level value when the Flow reaches it. The Invert option changes the test to "not above." This is a percentage, not lux, and the reading may stay unchanged until the sensor next reports.

## Arguments

| Argument | Type and allowed values |
| --- | --- |
| **device** (device) | Select one paired MoLiTe Sensor device. |
| **level** (level) | number (minimum 0, maximum 100, step 10); example 50% |

Every card is tied to a device of this type. Choose the paired device in the Device field.

## Output tokens

This card provides no output tokens.

## Example

Set level to 50. The condition is true at 60%, false at 50%; select Invert for the opposite result.

## Related pages

* [MoLiTe Sensor Flowcards](Devices-MoLiTe-Sensor-Flowcards)
* [All MoLiTe Sensor Conditions](Devices-MoLiTe-Sensor-Flowcards-Conditions)
* [All Flow cards](Flows)
