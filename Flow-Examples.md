# Flow examples

These examples use the BeNext cards available in the current app source. In each example, the BeNext card is the **When** card and a Homey action is the **Then** card. Choose the actual notification recipient or controlled device in your own Homey; the sample values below are safe examples, not required values.

## Contents

* [Light-level notification](#example-light-level-notification)
* [Tag Reader arrival notification](#example-tag-reader-arrival)
* [Scene Controller double press](#example-scene-controller-double-press)

## Example: light-level notification

**Before you start:** Pair a [MoLiTe Sensor](Devices-MoLiTe-Sensor) and create a Homey Flow.

1. Set **When** to **MoLiTe Sensor → The light level rose above a value**.
2. Select your sensor and set the level to 50.
3. Add a Homey notification action. In its message, insert the BeNext **Light level (%)** token from the When card.
4. Save the Flow. When the sensor reports a new level above 50%, Homey runs it and the notification includes the measured percentage.

The threshold card fires only when a reported value crosses from 50% or less to above 50%; a reading of exactly 50% does not count as above. The sensor reports in 10% steps when it wakes, so this is not a continuous lux reading. The first reading cannot establish a crossing because there is no earlier value to compare.

See the [trigger reference](Devices-MoLiTe-Sensor-Flowcards-Triggers-Light-level-rose-above-a-value).

## Example: Tag Reader arrival

**Before you start:** Pair a [Tag Reader (500)](Devices-Tag-Reader-500), allow registration in [App settings](App-Settings#allow-tag-registration), scan a tag, add a person, assign the tag ID, and save the user settings.

1. Create a Homey Flow and choose **Tag Reader (500) → User is home** as **When**.
2. Select the Tag Reader.
3. Add a Homey notification as **Then** and insert the **Username** token into the message, for example: the person's name followed by “is home”.
4. Save the Flow and scan the person's assigned tag to report home.

Homey runs the Flow with the matching person name and numeric user/tag IDs. A home event also changes that person's stored status. If the system was armed, the same event changes it to disarmed and the separate **System disarmed** trigger runs.

If you instead want a Flow only on the system-state change, use **System armed** or **System disarmed**. These are transition events, not a periodic status check; use the **Is armed** condition to check the current state.

See the [Tag Reader trigger reference](Devices-Tag-Reader-500-Flowcards-Triggers-User-is-home).

## Example: Scene Controller double press

**Before you start:** Pair a [Scene Controller](Devices-Scene-Controller) and create a Homey Flow.

1. Set **When** to **Scene Controller → A button is pressed**.
2. Select the device, choose button 1, and choose **pressed twice**.
3. Connect the Flow to the Homey action you want, such as switching a light.
4. Save and double-press button 1. The Flow should run once for that button and press type.

The device reports seven buttons. A single press and a double press are separate events; the **Any button is pressed** card can instead provide the button number and single/double as tokens.

See [Scene Controller Flowcards](Devices-Scene-Controller-Flowcards).

## More examples

* [All active cards](Flows)
* [Tag Reader people, tags, and event history](App-Settings)
* [Device settings and limitations](Devices)