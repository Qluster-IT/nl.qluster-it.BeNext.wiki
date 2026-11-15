[Home](Home) / [Devices](Devices) / [Tag Reader (500)](Devices-Tag-Reader-500) / [Flowcards](Devices-Tag-Reader-500-Flowcards) / [Triggers](Devices-Tag-Reader-500-Flowcards-Triggers)

# User is home

**Type:** trigger
**Device:** [Tag Reader (500)](Devices-Tag-Reader-500)

Runs when the Tag Reader reports a home event.

## Behavior

A matched person's status is set to home. The card includes User ID, Username, and Tag ID tokens. If an event cannot be matched to a configured person, it can still trigger with user ID -1 and an empty username; it will not update a person record.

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

## Example

Send a notification that includes the Username token when a person arrives.

## Related pages

* [Tag Reader (500) Flowcards](Devices-Tag-Reader-500-Flowcards)
* [All Tag Reader (500) Triggers](Devices-Tag-Reader-500-Flowcards-Triggers)
* [All Flow cards](Flows)
