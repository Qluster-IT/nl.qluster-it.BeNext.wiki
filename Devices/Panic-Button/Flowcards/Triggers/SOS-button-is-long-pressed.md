[Home](../../../../Home) / [Devices](../../../../Devices) / [Panic Button](../../../Panic-Button) / [Flowcards](../../Flowcards) / [Triggers](../Triggers)

# SOS button is long pressed

**Type:** trigger
**Device:** [Panic Button](../../../Panic-Button)

Runs when the device reports that the SOS button was held.

## Behavior

The driver maps the device's SOS alarm report to this trigger; current driver notes describe a long press as about two seconds. Repeated copies of the same radio report within one second are ignored. No output tokens are provided.

## Arguments

| Argument | Type and allowed values |
| --- | --- |
| **device** (device) | Select one paired Panic Button device. |

Every card is tied to a device of this type. Choose the paired device in the Device field.

## Output tokens

This card provides no output tokens.

## Example

Use it as the When card for a Homey alert or another emergency-response Flow.

## Related pages

* [Panic Button Flowcards](../../Flowcards)
* [All Panic Button Triggers](../Triggers)
* [All Flow cards](../../../../Flows)
