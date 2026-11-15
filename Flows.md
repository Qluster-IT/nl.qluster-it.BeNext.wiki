# Flows

All BeNext-specific Flow cards are attached to a device. Choose the device first, then open its **Flowcards** page to browse cards by Triggers, Conditions, and Actions. Each table links to a separate card reference. There are no separate app-only Flow cards in the current inventory.

## Device Flowcards

### [MoLiTe Sensor](Devices/MoLiTe-Sensor/Flowcards)

| Card | Purpose |
| --- | --- |
| [The light level changed](Devices/MoLiTe-Sensor/Flowcards/Triggers/Light-level-changed) | Runs when the sensor reports a different light-level percentage. |
| [The light level rose above a value](Devices/MoLiTe-Sensor/Flowcards/Triggers/Light-level-rose-above-a-value) | Runs when a new light reading crosses from at or below the selected percentage to above it. |
| [The light level dropped below a value](Devices/MoLiTe-Sensor/Flowcards/Triggers/Light-level-dropped-below-a-value) | Runs when a new light reading crosses from at or above the selected percentage to below it. |
| [The light level is above a value](Devices/MoLiTe-Sensor/Flowcards/Conditions/Light-level-is-above-a-value) | Checks whether the current light percentage is strictly greater than the selected level. |

### [Panic Button](Devices/Panic-Button/Flowcards)

| Card | Purpose |
| --- | --- |
| [SOS button is long pressed](Devices/Panic-Button/Flowcards/Triggers/SOS-button-is-long-pressed) | Runs when the device reports that the SOS button was held. |
| [SOS button is pressed](Devices/Panic-Button/Flowcards/Triggers/SOS-button-is-pressed) | Runs when the device reports a short SOS press. |
| [Lock button is pressed](Devices/Panic-Button/Flowcards/Triggers/Lock-button-is-pressed) | Runs when the Lock button report is received. |
| [Unlock button is pressed](Devices/Panic-Button/Flowcards/Triggers/Unlock-button-is-pressed) | Runs when the Unlock button report is received. |

### [Scene Controller](Devices/Scene-Controller/Flowcards)

| Card | Purpose |
| --- | --- |
| [A button is pressed](Devices/Scene-Controller/Flowcards/Triggers/A-button-is-pressed) | Runs for one selected button and press type. |
| [Any button is pressed](Devices/Scene-Controller/Flowcards/Triggers/Any-button-is-pressed) | Runs on any button and makes the button number and press type available as tokens. |

### [Tag Reader (500)](Devices/Tag-Reader-500/Flowcards)

| Card | Purpose |
| --- | --- |
| [User is away](Devices/Tag-Reader-500/Flowcards/Triggers/User-is-away) | Runs when the Tag Reader reports an away event. |
| [User is home](Devices/Tag-Reader-500/Flowcards/Triggers/User-is-home) | Runs when the Tag Reader reports a home event. |
| [System armed](Devices/Tag-Reader-500/Flowcards/Triggers/System-armed) | Runs when an away event changes the shared Tag Reader system state from disarmed to armed. |
| [System disarmed](Devices/Tag-Reader-500/Flowcards/Triggers/System-disarmed) | Runs when a home event changes the shared Tag Reader system state from armed to disarmed. |
| [Is home](Devices/Tag-Reader-500/Flowcards/Conditions/Is-home) | Checks whether the selected person's stored status is home; the card can also test the inverse. |
| [Is armed](Devices/Tag-Reader-500/Flowcards/Conditions/Is-armed) | Checks the current shared system armed state; the card can also test the inverse. |
| [Mark as away](Devices/Tag-Reader-500/Flowcards/Actions/Mark-person-as-away) | Sets the selected app person's stored status to away. |
| [Mark as home](Devices/Tag-Reader-500/Flowcards/Actions/Mark-person-as-home) (labelled "Mark as homey" in the app) | Sets the selected app person's stored status to home. |

### [Window/Door Sensor](Devices/Window-Door-Sensor/Flowcards)

| Card | Purpose |
| --- | --- |
| [Doorbell is pressed](Devices/Window-Door-Sensor/Flowcards/Triggers/Doorbell-is-pressed) | Runs when the configured external contact is detected as pressed. |
| [Doorbell is released](Devices/Window-Door-Sensor/Flowcards/Triggers/Doorbell-is-released) | Runs when the configured external contact is released. |

## Related guides

* [Flow examples](Flow-Examples)
* [Devices](Devices)
* [App settings](App-Settings)
