[Home](Home) / [Devices](Devices) / [MoLiTe Sensor](Devices-MoLiTe-Sensor) / [Flowcards](Devices-MoLiTe-Sensor-Flowcards) / [Triggers](Devices-MoLiTe-Sensor-Flowcards-Triggers)

# The light level dropped below a value

**Type:** trigger
**Device:** [MoLiTe Sensor](Devices-MoLiTe-Sensor)

Runs when a new light reading crosses from at or above the selected percentage to below it.

## Behavior

The crossing is strict: the previous value must be greater than or equal to the selected level and the new value must be lower. The first report cannot establish a crossing. Measurements arrive in 10% steps when the sensor wakes.

## Arguments

| Argument | Type and allowed values |
| --- | --- |
| **device** (device) | Select one paired MoLiTe Sensor device. |
| **level** (level) | number (minimum 0, maximum 100, step 10); example 50% |

Every card is tied to a device of this type. Choose the paired device in the Device field.

## Output tokens

| Token | Type | Example |
| --- | --- |
| **Light level (%)** (light_level) | number | 20 |

## Example

Set level to 30. A change from 30% to 20% runs the card; a reading of exactly 30% does not.

## Related pages

* [MoLiTe Sensor Flowcards](Devices-MoLiTe-Sensor-Flowcards)
* [All MoLiTe Sensor Triggers](Devices-MoLiTe-Sensor-Flowcards-Triggers)
* [All Flow cards](Flows)
