[Home](Home) / [Devices](Devices) / [Tag Reader (500)](Devices-Tag-Reader-500) / [Flowcards](Devices-Tag-Reader-500-Flowcards) / [Triggers](Devices-Tag-Reader-500-Flowcards-Triggers)

# System armed

**Type:** trigger
**Device:** [Tag Reader (500)](Devices-Tag-Reader-500)

Runs when an away event changes the shared Tag Reader system state from disarmed to armed.

## Behavior

The shared system becomes armed on an away event only when it was previously disarmed. The trigger includes User ID, Username, Tag ID, and Keypad ID tokens. An away event while already armed does not make another armed transition.

## Arguments

| Argument | Type and allowed values |
| --- | --- |
| **device** (device) | Select one paired Tag Reader (500) device. |

Every card is tied to a device of this type. Choose the paired device in the Device field.

## Output tokens

| Token | Type | Example |
| --- | --- |
| **User ID** (userId) | number | 2 |
| **Username** (userName) | string | Test |
| **Tag ID** (tagId) | number | 1 |
| **Keypad ID** (deviceId) | string | 123x |

## Example

Use it to notify the household once when the system changes to armed.

## Related pages

* [Tag Reader (500) Flowcards](Devices-Tag-Reader-500-Flowcards)
* [All Tag Reader (500) Triggers](Devices-Tag-Reader-500-Flowcards-Triggers)
* [All Flow cards](Flows)
