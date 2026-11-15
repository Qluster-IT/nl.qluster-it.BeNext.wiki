[Home](Home) / [Devices](Devices) / [MoLiTe Sensor](Devices-MoLiTe-Sensor) / [Flowcards](Devices-MoLiTe-Sensor-Flowcards) / [Triggers](Devices-MoLiTe-Sensor-Flowcards-Triggers)

# The light level rose above a value

**Type:** trigger
**Device:** [MoLiTe Sensor](Devices-MoLiTe-Sensor)

Runs when a new light reading crosses from at or below the selected percentage to above it.

## Behavior

The crossing is strict: the previous value must be less than or equal to the selected level and the new value must be greater. The card needs an earlier reading to compare with, so the first report does not count as a crossing. Measurements arrive in 10% steps when the sensor wakes.

## Arguments

| Argument | Type and allowed values |
| --- | --- |
| **device** (device) | Select one paired MoLiTe Sensor device. |
| **level** (level) | number (minimum 0, maximum 100, step 10); example 50% |

Every card is tied to a device of this type. Choose the paired device in the Device field.

## Output tokens

| Token | Type | Example |
| --- | --- |
| **Light level (%)** (light_level) | number | 60 |

## Example

Set level to 50. A change from 50% to 60% runs the card; a reading of exactly 50% does not.

## Related pages

* [MoLiTe Sensor Flowcards](Devices-MoLiTe-Sensor-Flowcards)
* [All MoLiTe Sensor Triggers](Devices-MoLiTe-Sensor-Flowcards-Triggers)
* [All Flow cards](Flows)
