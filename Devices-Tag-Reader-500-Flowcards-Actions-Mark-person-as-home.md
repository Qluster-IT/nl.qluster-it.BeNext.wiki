[Home](Home) / [Devices](Devices) / [Tag Reader (500)](Devices-Tag-Reader-500) / [Flowcards](Devices-Tag-Reader-500-Flowcards) / [Actions](Devices-Tag-Reader-500-Flowcards-Actions)

# Mark as home

**Type:** action
**Device:** [Tag Reader (500)](Devices-Tag-Reader-500)

**Label shown in Homey:** "Mark as homey". This is a wording typo in the app; the action marks the selected person as home.

Sets the selected app person's stored status to home.

## Behavior

Choose a person configured in BeNext app settings. This action changes that person's home/away record; it does not itself disarm the shared system or emit a User is home trigger.

## Arguments

| Argument | Type and allowed values |
| --- | --- |
| **device** (device) | Select one paired Tag Reader (500) device. |
| **person** (person) | Choose a person configured in BeNext app settings. |

Every card is tied to a device of this type. Choose the paired device in the Device field.

## Output tokens

This card provides no output tokens.

## Example

Run it when another presence source reports that a configured person has arrived.

## Related pages

* [Tag Reader (500) Flowcards](Devices-Tag-Reader-500-Flowcards)
* [All Tag Reader (500) Actions](Devices-Tag-Reader-500-Flowcards-Actions)
* [All Flow cards](Flows)
