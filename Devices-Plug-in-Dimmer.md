[Home](../Home) / [Devices](../Devices) / Plug-in Dimmer

# Plug-in Dimmer

A plug-in light dimmer with power and energy measurements.

![BeNext Plug-in Dimmer product image](https://raw.githubusercontent.com/Qluster-IT/nl.qluster-it.BeNext/master/drivers/plug_in_dimmer/assets/images/small.png)
*Product image from the BeNext app repository.*

## Contents

* [Capabilities](#capabilities)
* [Pairing](#pairing)
* [Behavior and limitations](#behavior-and-limitations)
* [Settings](#settings)

## Capabilities

* **onoff** - Switch the device or siren on and off.
* **dim** - Set the dimming level.
* **measure_power** - Current electrical power, in watts.
* **meter_power** - Accumulated energy, in kilowatt-hours.

## Pairing

In Homey, add a device from the **BeNext** app and select **Plug-in Dimmer**. Put the device into inclusion mode as follows:

Press and hold the button on the device for a few seconds, then let go.

Keep the device near Homey during inclusion. For battery-powered models, use a fresh battery and wake the device when Homey asks. Follow the on-screen pairing prompts if they differ from the short summary here.

## Behavior and limitations

The driver exposes light controls and electrical measurements; power/energy are polled every 15 minutes. Its three device settings control metering report thresholds and the state after power returns.

## Settings

These are the setting defaults in the app source. For the Built-in Dimmer and Energy Switch+, the app reads supported configuration values from the device once and displays those values when it can. Other battery-powered settings may wait for a wake-up; follow the note above.

### Wattage report threshold (%)

**Setting ID:** meter_report_percentage

**Default:** 20.

How much must the Wattage change (in percentage) before the value is being send. Range: 1 - 100 Allowed range: 1 to 100.

### Wattage report threshold (W)

**Setting ID:** meter_report_watt

**Default:** 5.

How much must the Wattage change (in Watt) before the value is being send. Range: 5 - 255. Allowed range: 5 to 255.

### Save power-off state

**Setting ID:** save_state

**Default:** Always off.

State after power disruption. Choices: 0 = Always off; 1 = Restore previous state.


## Related pages

* [All devices](../Devices)
* [Flow examples](../Flow-Examples)
* [Troubleshooting](../Troubleshooting)
