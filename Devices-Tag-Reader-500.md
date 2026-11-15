[Home](../Home) / [Devices](../Devices) / Tag Reader (500)

# Tag Reader (500)

A Z-Wave RFID/code reader with Homey user presence, tag management, and alarm-state reporting.

![BeNext Tag Reader (500) product image](https://raw.githubusercontent.com/Qluster-IT/nl.qluster-it.BeNext/master/drivers/tag_reader_500/assets/images/small.png)
*Product image from the BeNext app repository.*

## Contents

* [Capabilities](#capabilities)
* [Pairing](#pairing)
* [Behavior and limitations](#behavior-and-limitations)
* [Settings](#settings)
* [Flowcards](Tag-Reader-500/Flowcards)

## Capabilities

* **measure_battery** - Battery charge reported by the device.
* **alarm_tamper** - Whether the device reports tampering.
* **user_code_report** - A reader code/tag report capability used by the driver.
* **homealarm_state** - Homey alarm-state control/status for this reader.
* **my_gateway_control** - A declared gateway-event capability; the current driver notes that gateway confirmation is not implemented.

## Pairing

In Homey, add a device from the **BeNext** app and select **Tag Reader (500)**. Put the device into inclusion mode as follows:

For the Tag Reader, hold the tamper switch for about a second until the indicator LED blinks once per second, then release. For the Tag Reader 500 (Z-Wave Plus), hold the Enter button for two seconds until the LED blinks briefly, then release.

Keep the device near Homey during inclusion. For battery-powered models, use a fresh battery and wake the device when Homey asks. Follow the on-screen pairing prompts if they differ from the short summary here.

## Behavior and limitations

New tags are enrolled only when app-wide tag registration is enabled and the system is not armed. A registered tag must be assigned to a person in app settings. Tag events update that person's home/away status; an away event arms the shared system state, and a home event disarms it. The app event log keeps the latest 50 entries. The source also declares a gateway-event capability, but its driver comments say gateway confirmation is not implemented.

The app settings page stores tag records and people; it does not display raw RFID values. Registration starts disabled until you enable it, and unknown tags are rejected while the system is armed. See [App settings](../App-Settings#manage-people-and-tags).

## Settings

These are the setting defaults in the app source. For the Built-in Dimmer and Energy Switch+, the app reads supported configuration values from the device once and displays those values when it can. Other battery-powered settings may wait for a wake-up; follow the note above.

### Reset to factory settings

**Setting ID:** set_to_default

**Default:** Don't reset settings.

Set all configuration values to default values (factory settings). Choices: 170 = Don't reset settings; 3 = Reset to factory settings.

### Feedback time

**Setting ID:** feedback_time

**Default:** 15.

To configure the time the beep is automatically turned off in seconds (0 = off, 1 - 244 = value in seconds, 255 = not turned off, default 15). Allowed range: 0 to 255.

### Feedback timeout

**Setting ID:** feedback_timeout

**Default:** 0.

To configure the timeout to wait for a WAKEUP_NO_MORE_INFORMATION before the error beep is automatically sound. The error beeps are fixed 8 beeps shortly after each other (0 = off, 1 - 255 = value in seconds. Default 0). Allowed range: 0 to 255.

### Feedback beeps per second

**Setting ID:** feedback_beeps_per_second

**Default:** 2.

To configure the number of beeps per second. Every beep is fixed about 10ms (0 = off, 1 - 255 = number of beeps per second. Default: 2) Allowed range: 0 to 255.

### Always awake mode

**Setting ID:** always_awake_mode

**Default:** Mode 1, normal operating mode.

The app does not provide additional help text for this setting. Choices: 0 = Mode 1, normal operating mode; 3 = Always awake mode, Z-Wave chip is always on to request e.g. version or manufacturer id.

For **Feedback time**, the source describes 0 as off, 1-244 seconds, and 255 as never turning off; values 245-254 are not explained. Avoid relying on those unspecified values.

## Flowcards

See the [Flowcards overview](Tag-Reader-500/Flowcards) for the full Trigger, Condition, and Action inventory.

## Related pages

* [All devices](../Devices)
* [Flow examples](../Flow-Examples)
* [Troubleshooting](../Troubleshooting)
