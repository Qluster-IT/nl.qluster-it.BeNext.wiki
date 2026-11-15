[Home](../Home) / [Devices](../Devices) / Heating Control

# Heating Control

A BeNext module for an OpenTherm thermostat, with room temperature and target-temperature control.

![BeNext Heating Control product image](https://raw.githubusercontent.com/Qluster-IT/nl.qluster-it.BeNext/master/drivers/heating_control/assets/images/small.png)
*Product image from the BeNext app repository.*

## Contents

* [Capabilities](#capabilities)
* [Pairing](#pairing)
* [Behavior and limitations](#behavior-and-limitations)
* [Settings](#settings)

## Capabilities

* **measure_temperature** - Measured temperature, in °C.
* **target_temperature** - The thermostat target, in °C.
* **measure_pressure** - Measured air pressure.
* **measure_temperature.outside** - Outside temperature, in °C.

## Pairing

In Homey, add a device from the **BeNext** app and select **Heating Control**. Put the device into inclusion mode as follows:

Press and hold the button on the front of the device until the LED starts to blink. Release the button to start inclusion.

Keep the device near Homey during inclusion. For battery-powered models, use a fresh battery and wake the device when Homey asks. Follow the on-screen pairing prompts if they differ from the short summary here.

## Behavior and limitations

The module sits between an OpenTherm thermostat and the boiler. Its target temperature is the absolute thermostat setpoint, calculated from the thermostat's Heating 1 reference plus a signed 0.1 °C override. If the requested value is outside the override range, the driver moves the reference and sets a zero offset. It polls the setpoint every five minutes as a fallback and requests room temperature, pressure, and outside temperature.

## Settings

These are the setting defaults in the app source. For the Built-in Dimmer and Energy Switch+, the app reads supported configuration values from the device once and displays those values when it can. Other battery-powered settings may wait for a wake-up; follow the note above.

### Temperature schedule override

**Setting ID:** override_mode

**Default:** Temporary.

The app does not provide additional help text for this setting. Choices: 1 = Temporary; 2 = Permanently.

### Setpoint report difference

**Setting ID:** setpoint_update_difference

**Default:** 5.

How much the setpoint must change (in 0.1 °C) before the device reports it. Allowed range: 1 to 255.

### Status auto report

**Setting ID:** status_auto_report

**Default:** Enabled.

The app does not provide additional help text for this setting. Choices: 0 = Disabled; 255 = Enabled.

### Internal thermostat schedule

**Setting ID:** thermostat_schedule

**Default:** Disabled.

The app does not provide additional help text for this setting. Choices: 0 = Disabled; 255 = Enabled.


## Related pages

* [All devices](../Devices)
* [Flow examples](../Flow-Examples)
* [Troubleshooting](../Troubleshooting)
