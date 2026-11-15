[Home](Home) / [Devices](Devices) / Window/Door Sensor

# Window/Door Sensor

A battery contact sensor with temperature, tamper, and an external contact for a doorbell or similar switch.

![BeNext Window/Door Sensor product image](https://raw.githubusercontent.com/Qluster-IT/nl.qluster-it.BeNext/master/drivers/window_door_sensor/assets/images/small.png)
*Product image from the BeNext app repository.*

## Contents

* [Capabilities](#capabilities)
* [Pairing](#pairing)
* [Behavior and limitations](#behavior-and-limitations)
* [Settings](#settings)
* [Flowcards](Devices-Window-Door-Sensor-Flowcards)

## Capabilities

* **alarm_contact** - Whether the main door/window contact is open.
* **alarm_generic** - External-contact alarm state; it follows the external-contact type setting.
* **alarm_tamper** - Whether the device reports tampering.
* **measure_temperature** - Measured temperature, in °C.
* **measure_battery** - Battery charge reported by the device.

## Pairing

In Homey, add a device from the **BeNext** app and select **Window/Door Sensor**. Put the device into inclusion mode as follows:

Remove the backplate of the device and hold the tamper button for 2 seconds.

Keep the device near Homey during inclusion. For battery-powered models, use a fresh battery and wake the device when Homey asks. Follow the on-screen pairing prompts if they differ from the short summary here.

## Behavior and limitations

The main contact drives the open/closed state. The screw-terminal external contact appears as an alarm state and can be configured as normally open or normally closed. The driver debounces short/repeated contact reports; the doorbell released Flow waits until at least three seconds after a press so a short press can still run a chime Flow.

The external-contact debounce settings are applied at the next wake-up. The driver also configures the Homey controller as the destination for reports.

The external contact state and the main door/window contact are separate. The doorbell **released** trigger is delayed until at least three seconds after a press.

## Settings

These are the setting defaults in the app source. For the Built-in Dimmer and Energy Switch+, the app reads supported configuration values from the device once and displays those values when it can. Other battery-powered settings may wait for a wake-up; follow the note above.

### External contact

**Setting ID:** external_contact_type

**Default:** Normally open (doorbell).

Normally open: the contact closes when pressed, like a doorbell button. Normally closed: the contact opens when triggered. Choices: normally_open = Normally open (doorbell); normally_closed = Normally closed.

### External contact delay when opened

**Setting ID:** external_debounce_on

**Default:** 0.

Seconds the external contact must stay open before it is reported, e.g. for a bed sensor. Saved the next time the sensor wakes up. Allowed range: 0 to 255.

### External contact delay when closed

**Setting ID:** external_debounce_off

**Default:** 0.

Seconds the external contact must stay closed before it is reported. Saved the next time the sensor wakes up. Allowed range: 0 to 255.

## Flowcards

See the [Flowcards overview](Devices-Window-Door-Sensor-Flowcards) for the full Trigger, Condition, and Action inventory.

## Related pages

* [All devices](Devices)
* [Flow examples](Flow-Examples)
* [Troubleshooting](Troubleshooting)
