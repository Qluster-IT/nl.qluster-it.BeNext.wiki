[Home](../Home) / [Devices](../Devices) / Built-in Dimmer

# Built-in Dimmer

A built-in light dimmer with on/off, dimming, power, and energy readings.

![BeNext Built-in Dimmer product image](https://raw.githubusercontent.com/Qluster-IT/nl.qluster-it.BeNext/master/drivers/built_in_dimmer/assets/images/small.png)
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

In Homey, add a device from the **BeNext** app and select **Built-in Dimmer**. Put the device into inclusion mode as follows:

When the light is off, switch the wall switch once. After two seconds, switch it back to start inclusion.

Keep the device near Homey during inclusion. For battery-powered models, use a fresh battery and wake the device when Homey asks. Follow the on-screen pairing prompts if they differ from the short summary here.

## Behavior and limitations

The driver listens for wall-switch reports as well as Homey commands. It refreshes accumulated energy every 15 minutes. On first initialization it reads supported configuration values from the device and stores that it has completed the one-time read.

## Settings

These are the setting defaults in the app source. For the Built-in Dimmer and Energy Switch+, the app reads supported configuration values from the device once and displays those values when it can. Other battery-powered settings may wait for a wake-up; follow the note above.

### Wall switch type

**Setting ID:** button_type

**Default:** Toggle switch: every flip switches, flip twice quickly to dim.

How the dimmer reacts to the wall switch. Choices: 0 = Push button: toggle on press; 1 = Push button: toggle on press, dim while held; 2 = Toggle switch: every flip switches, flip twice quickly to dim.

### Dimming

**Setting ID:** dimming_enabled

**Default:** On.

When off, the light only switches on and off, without dimming or fading.

### Dim speed

**Setting ID:** dim_speed

**Default:** 3.

Time per 1 % step when dimming, in steps of 10 ms. 3 = 30 ms per step, about 3 s from off to full. Range: 1 - 255 Allowed range: 1 to 255.

### Fade-on speed

**Setting ID:** fade_up_speed

**Default:** 1.

Time per 1 % step when switching on, in steps of 10 ms. 1 = 10 ms per step, about 1 s from off to full. Range: 1 - 255 Allowed range: 1 to 255.

### Fade-off speed

**Setting ID:** fade_down_speed

**Default:** 1.

Time per 1 % step when switching off, in steps of 10 ms. 1 = 10 ms per step, about 1 s from off to full. Range: 1 - 255 Allowed range: 1 to 255.

### Wattage report threshold (%)

**Setting ID:** meter_report_percentage

**Default:** 20.

How much must the Wattage change (in percentage) before the value is being send. Range: 10 - 100 Allowed range: 10 to 100.

### Wattage report threshold (W)

**Setting ID:** meter_report_watt

**Default:** 10.

How much must the Wattage change (in Watt) before the value is being send. Range: 5 - 255 Allowed range: 5 to 255.

### Wattage report interval (s)

**Setting ID:** meter_report_time

**Default:** 10.

Minimum time between two automatic wattage reports, in seconds. Range: 10 - 255 Allowed range: 10 to 255.

### Save power-off state

**Setting ID:** save_state

**Default:** Always off.

State after power disruption. Choices: 0 = Always off; 1 = Restore previous state.


## Related pages

* [All devices](../Devices)
* [Flow examples](../Flow-Examples)
* [Troubleshooting](../Troubleshooting)
