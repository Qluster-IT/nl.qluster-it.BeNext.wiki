[Home](Home) / [Devices](Devices) / [Tag Reader (500)](Devices-Tag-Reader-500) / [Flowcards](Devices-Tag-Reader-500-Flowcards) / [Conditions](Devices-Tag-Reader-500-Flowcards-Conditions)

# Is armed

**Type:** condition
**Device:** [Tag Reader (500)](Devices-Tag-Reader-500)

Checks the current shared system armed state; the card can also test the inverse.

## Behavior

This reads the app's stored system state. Tag Reader away events arm it and home events disarm it. The inverse option tests not armed

## Arguments

| Argument | Type and allowed values |
| --- | --- |
| **device** (device) | Select one paired Tag Reader (500) device. |

Every card is tied to a device of this type. Choose the paired device in the Device field.

## Output tokens

This card provides no output tokens.

## Example

Add this condition before a security-related action to check whether the current Tag Reader system state is armed.

## Related pages

* [Tag Reader (500) Flowcards](Devices-Tag-Reader-500-Flowcards)
* [All Tag Reader (500) Conditions](Devices-Tag-Reader-500-Flowcards-Conditions)
* [All Flow cards](Flows)
