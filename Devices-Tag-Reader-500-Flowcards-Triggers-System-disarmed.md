[Home](Home) / [Devices](Devices) / [Tag Reader (500)](Devices-Tag-Reader-500) / [Flowcards](Devices-Tag-Reader-500-Flowcards) / [Triggers](Devices-Tag-Reader-500-Flowcards-Triggers)

# System disarmed

**Type:** trigger
**Device:** [Tag Reader (500)](Devices-Tag-Reader-500)

Runs when a home event changes the shared Tag Reader system state from armed to disarmed.

## Behavior

The trigger includes User ID, Username, Tag ID, and RFID keypad ID tokens. A home event while the system is already disarmed does not make another disarmed transition.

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
| **RFID keypad ID** (deviceId) | string | 123x |

## Example

Use it to notify the household once when the system changes to disarmed.

## Related pages

* [Tag Reader (500) Flowcards](Devices-Tag-Reader-500-Flowcards)
* [All Tag Reader (500) Triggers](Devices-Tag-Reader-500-Flowcards-Triggers)
* [All Flow cards](Flows)
