[Home](Home) / [Devices](Devices) / MoLiTe Sensor

# MoLiTe Sensor

A battery motion sensor with temperature and percentage-based light-level measurements.

![BeNext MoLiTe Sensor product image](https://raw.githubusercontent.com/Qluster-IT/nl.qluster-it.BeNext/master/drivers/molite_sensor/assets/images/small.png)
*Product image from the BeNext app repository.*

## Contents

* [Capabilities](#capabilities)
* [Pairing](#pairing)
* [Behavior and limitations](#behavior-and-limitations)
* [Settings](#settings)
* [Flowcards](Devices-MoLiTe-Sensor-Flowcards)

## Capabilities

* **alarm_motion** - Whether motion is currently detected.
* **alarm_tamper** - Whether the device reports tampering.
* **light_level** - Measured light level as a percentage, in 10% steps; it is not lux.
* **measure_temperature** - Measured temperature, in °C.
* **measure_battery** - Battery charge reported by the device.

## Pairing

In Homey, add a device from the **BeNext** app and select **MoLiTe Sensor**. Put the device into inclusion mode as follows:

Remove the backplate of the device and hold the tamper button for 2 seconds.

Keep the device near Homey during inclusion. For battery-powered models, use a fresh battery and wake the device when Homey asks. Follow the on-screen pairing prompts if they differ from the short summary here.

## Behavior and limitations

Motion is reported by the device and resets the motion timer. Light is a percentage rather than lux and is read in 10% steps when the sensor wakes. Temperature offset takes effect on a later temperature report. Threshold Flows require a new light-level value to cross the selected boundary.

Settings for motion timing are sent when the device wakes. To wake it for a configuration update, remove the backplate and hold the tamper button for four seconds.

## Settings

These are the setting defaults in the app source. For the Built-in Dimmer and Energy Switch+, the app reads supported configuration values from the device once and displays those values when it can. Other battery-powered settings may wait for a wake-up; follow the note above.

### Motion pause (s)

**Setting ID:** mode_timeout

**Default:** 900.

After motion is detected, the sensor stops looking for motion for this many seconds to save battery. Motion is reported as off after this time plus the switch-off time without motion. Saved the next time the sensor wakes up: remove it from the backplate and hold the tamper button for 4 seconds to wake it up. Allowed range: 1 to 32767.

### Switch-off time (s)

**Setting ID:** switch_off_time

**Default:** 2700.

Seconds without motion, after the motion pause, before motion is reported as off. New motion in this time starts the motion pause again. Allowed range: 1 to 32767.

### Motion sensitivity

**Setting ID:** sensitivity

**Default:** 80.

0 is the least sensitive, 127 the most sensitive. Allowed range: 0 to 127.

### Temperature offset (°C)

**Setting ID:** temperature_offset

**Default:** 0.

Added to the measured temperature, for example -3 if the sensor reads 3 °C too high. Applies from the next temperature report (every wake-up). Allowed range: -10 to 10.

## Flowcards

See the [Flowcards overview](Devices-MoLiTe-Sensor-Flowcards) for the full Trigger, Condition, and Action inventory.

## Related pages

* [All devices](Devices)
* [Flow examples](Flow-Examples)
* [Troubleshooting](Troubleshooting)
