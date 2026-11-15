[Home](../Home) / [Devices](../Devices) / Alarm Sound

# Alarm Sound

A Z-Wave siren that Homey can switch on and off.

![BeNext Alarm Sound product image](https://raw.githubusercontent.com/Qluster-IT/nl.qluster-it.BeNext/master/drivers/alarm_sound/assets/images/small.png)
*Product image from the BeNext app repository.*

## Contents

* [Capabilities](#capabilities)
* [Pairing](#pairing)
* [Behavior and limitations](#behavior-and-limitations)
* [Settings](#settings)

## Capabilities

* **onoff** - Switch the device or siren on and off.

## Pairing

In Homey, add a device from the **BeNext** app and select **Alarm Sound**. Put the device into inclusion mode as follows:

Press and hold the button until the red light starts blinking, then release to start inclusion.

Keep the device near Homey during inclusion. For battery-powered models, use a fresh battery and wake the device when Homey asks. Follow the on-screen pairing prompts if they differ from the short summary here.

## Behavior and limitations

The Alarm Sound driver exposes a siren on/off control. The three mode-index settings accept 0-6, but the current setting text does not define which sound or light each index selects, so the Wiki does not guess the mapping.

## Settings

These are the setting defaults in the app source. For the Built-in Dimmer and Energy Switch+, the app reads supported configuration values from the device once and displays those values when it can. Other battery-powered settings may wait for a wake-up; follow the note above.

### Destination routine enabled

**Setting ID:** destination_routine_enabled

**Default:** Routine is enabled.

Enables an internal routine that periodically checks the Z-Wave device in association group 2 by sending a test message. If transmission fails, the Alarm Sound will notify the user with a sound. Choices: 0 = Routine is disabled; 255 = Routine is enabled.

### Select index sound/light mode

**Setting ID:** sound_light_mode_index

**Default:** 1.

The index of the sound mode when a switch binary/basic set frame is received. Allowed range: 0 to 6.

### Power offline sound/light mode

**Setting ID:** power_offline_sound_light_mode

**Default:** 1.

The index of the sound mode the Alarm Sound will start when it is unplugged. Allowed range: 0 to 6.

### Error (destination routine failed) sound/light mode

**Setting ID:** destination_route_failed_sound_light_mode

**Default:** 1.

The index of the sound mode the Alarm Sound will play when it is unable to reach the device in association group 2. Allowed range: 0 to 6.


## Related pages

* [All devices](../Devices)
* [Flow examples](../Flow-Examples)
* [Troubleshooting](../Troubleshooting)
