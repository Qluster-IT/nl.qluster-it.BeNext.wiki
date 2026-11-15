[Home](Home) / [Devices](Devices) / Scene Controller

# Scene Controller

A seven-button battery remote that reports single and double presses.

![BeNext Scene Controller product image](https://raw.githubusercontent.com/Qluster-IT/nl.qluster-it.BeNext/master/drivers/scene_controller/assets/images/small.png)
*Product image from the BeNext app repository.*

## Contents

* [Capabilities](#capabilities)
* [Pairing](#pairing)
* [Behavior and limitations](#behavior-and-limitations)
* [Settings](#settings)
* [Flowcards](Devices-Scene-Controller-Flowcards)

## Capabilities

* **measure_battery** - Battery charge reported by the device.

## Pairing

In Homey, add a device from the **BeNext** app and select **Scene Controller**. Put the device into inclusion mode as follows:

Hold button 5 for 2 seconds, then release it.

Keep the device near Homey during inclusion. For battery-powered models, use a fresh battery and wake the device when Homey asks. Follow the on-screen pairing prompts if they differ from the short summary here.

## Behavior and limitations

The remote has seven buttons. A single press reports scenes 1-7 and a double press reports scenes 8-14. The driver converts them to button number plus single/double press, and suppresses duplicate radio frames for one second.

The double-press timing setting is sent at the next wake-up; hold a button for 18 seconds to wake the device.

Each press is classified as single or double from the scene number reported by the device.

## Settings

These are the setting defaults in the app source. For the Built-in Dimmer and Energy Switch+, the app reads supported configuration values from the device once and displays those values when it can. Other battery-powered settings may wait for a wake-up; follow the note above.

### Double press time

**Setting ID:** double_press_time

**Default:** 20.

Time (in 10 ms) to press a button a second time for a double press. Saved the next time the device wakes up: hold a button for 18 seconds to wake it up. Allowed range: 1 to 255.

## Flowcards

See the [Flowcards overview](Devices-Scene-Controller-Flowcards) for the full Trigger, Condition, and Action inventory.

## Related pages

* [All devices](Devices)
* [Flow examples](Flow-Examples)
* [Troubleshooting](Troubleshooting)
