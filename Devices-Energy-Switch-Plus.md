[Home](../Home) / [Devices](../Devices) / Energy Switch+

# Energy Switch+

A wall-plug energy switch with power, energy, overload limit, and manual-button settings.

![BeNext Energy Switch+ product image](https://raw.githubusercontent.com/Qluster-IT/nl.qluster-it.BeNext/master/drivers/energy_switch_plus/assets/images/small.png)
*Product image from the BeNext app repository.*

## Contents

* [Capabilities](#capabilities)
* [Pairing](#pairing)
* [Behavior and limitations](#behavior-and-limitations)
* [Settings](#settings)

## Capabilities

* **onoff** - Switch the device or siren on and off.
* **measure_power** - Current electrical power, in watts.
* **meter_power** - Accumulated imported energy, in kilowatt-hours.
* **meter_power.export** - Accumulated exported energy, when the device reports Energy Switch+ product type 32.

## Pairing

In Homey, add a device from the **BeNext** app and select **Energy Switch+**. Put the device into inclusion mode as follows:

Press and hold the button on the front of the device until the LED starts to blink. Release the button to start inclusion.

Keep the device near Homey during inclusion. For battery-powered models, use a fresh battery and wake the device when Homey asks. Follow the on-screen pairing prompts if they differ from the short summary here.

## Behavior and limitations

The Energy Switch+ reports imported energy separately from returned/exported energy. The driver adds the export-energy capability only when the device identifies as product type 32 (the Plus variant); it filters export reports out of the import measurements. Power and energy are refreshed on start and every 15 minutes. Supported configuration values are read from the device once.

The Energy Switch+ device definition supports more than one product type. The export-energy capability is added only when the device reports product type 32; it may not appear on another Energy Switch model.

## Settings

These are the setting defaults in the app source. For the Built-in Dimmer and Energy Switch+, the app reads supported configuration values from the device once and displays those values when it can. Other battery-powered settings may wait for a wake-up; follow the note above.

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

**Default:** 20.

Minimum time between two automatic wattage reports, in seconds. Range: 10 - 255 Allowed range: 10 to 255.

### Wattage decimals

**Setting ID:** power_decimals

**Default:** 0.

Number of decimals in the wattage reports. Choices: 0 = 0; 1 = 1; 2 = 2; 3 = 3.

### Power limit (W)

**Setting ID:** power_limit

**Default:** 3600.

The switch turns off when the power goes above this value. 0 = no limit. Range: 0 - 4500 Allowed range: 0 to 4500.

### Button protection

**Setting ID:** protection

**Default:** Off: the button works normally.

Protects the button on the switch against accidental use. Homey can always switch it. Choices: 0 = Off: the button works normally; 1 = Press the button three times quickly to switch; 2 = Button disabled.

### Save power-off state

**Setting ID:** save_state

**Default:** Always off.

State after power disruption. Choices: 0 = Always off; 1 = Restore previous state.


## Related pages

* [All devices](../Devices)
* [Flow examples](../Flow-Examples)
* [Troubleshooting](../Troubleshooting)
