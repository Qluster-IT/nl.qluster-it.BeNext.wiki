[Home](Home) / [Devices](Devices) / [Tag Reader (500)](Devices-Tag-Reader-500) / [Flowcards](Devices-Tag-Reader-500-Flowcards) / [Conditions](Devices-Tag-Reader-500-Flowcards-Conditions)

# Is home

**Type:** condition
**Device:** [Tag Reader (500)](Devices-Tag-Reader-500)

Checks whether the selected person's stored status is home; the card can also test the inverse.

## Behavior

Choose a person from the app's user list. Home is status 1 and away is status 0. If the person is missing, or their status is still unknown, the Flow reports an error instead of returning false. Use the inverse option to test not home

## Arguments

| Argument | Type and allowed values |
| --- | --- |
| **device** (device) | Select one paired Tag Reader (500) device. |
| **person** (person) | Choose a person configured in BeNext app settings. |

Every card is tied to a device of this type. Choose the paired device in the Device field.

## Output tokens

This card provides no output tokens.

## Example

After a User is home or User is away trigger, check this condition before choosing a person-specific action.

## Related pages

* [Tag Reader (500) Flowcards](Devices-Tag-Reader-500-Flowcards)
* [All Tag Reader (500) Conditions](Devices-Tag-Reader-500-Flowcards-Conditions)
* [All Flow cards](Flows)
