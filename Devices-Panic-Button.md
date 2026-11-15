[Home](Home) / [Devices](Devices) / Panic Button

# Panic Button

A battery remote with SOS, lock, and unlock buttons that trigger Homey Flows.

![BeNext Panic Button product image](https://raw.githubusercontent.com/Qluster-IT/nl.qluster-it.BeNext/master/drivers/panic_button/assets/images/small.png)
*Product image from the BeNext app repository.*

## Contents

* [Capabilities](#capabilities)
* [Pairing](#pairing)
* [Behavior and limitations](#behavior-and-limitations)
* [Settings](#settings)
* [Flowcards](Devices-Panic-Button-Flowcards)

## Capabilities

* **measure_battery** - Battery charge reported by the device.

## Pairing

In Homey, add a device from the **BeNext** app and select **Panic Button**. Put the device into inclusion mode as follows:

Hold the SOS button until the LED starts blinking, then release it.

Keep the device near Homey during inclusion. For battery-powered models, use a fresh battery and wake the device when Homey asks. Follow the on-screen pairing prompts if they differ from the short summary here.

## Behavior and limitations

The driver turns SOS, lock, and unlock reports into four Flow triggers. Its current device-code notes classify a long SOS press at about two seconds. Repeated radio reports for the same trigger within one second are ignored.

The hold-time setting is sent at the next wake-up; hold the SOS button for four seconds to wake the device.

Button events are Flow triggers rather than on-device Homey control buttons. A repeat of the same radio report within one second is filtered by the driver.

## Settings

These are the setting defaults in the app source. For the Built-in Dimmer and Energy Switch+, the app reads supported configuration values from the device once and displays those values when it can. Other battery-powered settings may wait for a wake-up; follow the note above.

### Hold time

**Setting ID:** press_time

**Default:** 100.

How long (in 10 ms) the SOS button must be held to count as held. Shorter presses count as pressed. Saved the next time the device wakes up: hold the button for 4 seconds to wake it up. Allowed range: 0 to 255.

### LED feedback time

**Setting ID:** led_feedback_time

**Default:** 100.

How long (in 10 ms) the LED stays on after the message is sent. Allowed range: 0 to 255.

## Flowcards

See the [Flowcards overview](Devices-Panic-Button-Flowcards) for the full Trigger, Condition, and Action inventory.

## Related pages

* [All devices](Devices)
* [Flow examples](Flow-Examples)
* [Troubleshooting](Troubleshooting)
