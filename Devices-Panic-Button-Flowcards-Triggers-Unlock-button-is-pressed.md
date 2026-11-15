[Home](Home) / [Devices](Devices) / [Panic Button](Devices-Panic-Button) / [Flowcards](Devices-Panic-Button-Flowcards) / [Triggers](Devices-Panic-Button-Flowcards-Triggers)

# Unlock button is pressed

**Type:** trigger
**Device:** [Panic Button](Devices-Panic-Button)

Runs when the Unlock button report is received.

## Behavior

The device reports the Unlock button through a Z-Wave BASIC_SET value. Repeated copies of the same radio report within one second are ignored. No output tokens are provided.

## Arguments

| Argument | Type and allowed values |
| --- | --- |
| **device** (device) | Select one paired Panic Button device. |

Every card is tied to a device of this type. Choose the paired device in the Device field.

## Output tokens

This card provides no output tokens.

## Example

Use it to start a Homey Flow that disarms a separate security system.

## Related pages

* [Panic Button Flowcards](Devices-Panic-Button-Flowcards)
* [All Panic Button Triggers](Devices-Panic-Button-Flowcards-Triggers)
* [All Flow cards](Flows)
