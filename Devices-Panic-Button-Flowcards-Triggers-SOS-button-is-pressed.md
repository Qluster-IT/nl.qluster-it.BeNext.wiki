[Home](Home) / [Devices](Devices) / [Panic Button](Devices-Panic-Button) / [Flowcards](Devices-Panic-Button-Flowcards) / [Triggers](Devices-Panic-Button-Flowcards-Triggers)

# SOS button is pressed

**Type:** trigger
**Device:** [Panic Button](Devices-Panic-Button)

Runs when the device reports a short SOS press.

## Behavior

The driver maps the SOS alarm report with an off value to this trigger; a long SOS press is a separate card. The current driver notes also map a double-click or a hold of about four seconds (used to wake the device) to this report. Repeated copies of the same radio report within one second are ignored. No output tokens are provided.

## Arguments

| Argument | Type and allowed values |
| --- | --- |
| **device** (device) | Select one paired Panic Button device. |

Every card is tied to a device of this type. Choose the paired device in the Device field.

## Output tokens

This card provides no output tokens.

## Example

Use it as the When card for a Homey notification when someone presses SOS.

## Related pages

* [Panic Button Flowcards](Devices-Panic-Button-Flowcards)
* [All Panic Button Triggers](Devices-Panic-Button-Flowcards-Triggers)
* [All Flow cards](Flows)
