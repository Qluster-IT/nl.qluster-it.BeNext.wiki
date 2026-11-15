[Home](../Home) / [Devices](../Devices) / P1 Dongle

# P1 Dongle

A Z-Wave bridge for smart-meter data from a P1 port: power, import energy, and gas readings.

![BeNext P1 Dongle product image](https://raw.githubusercontent.com/Qluster-IT/nl.qluster-it.BeNext/master/drivers/p1_dongle/assets/images/small.png)
*Product image from the BeNext app repository.*

## Contents

* [Capabilities](#capabilities)
* [Pairing](#pairing)
* [Behavior and limitations](#behavior-and-limitations)
* [Settings](#settings)

## Capabilities

* **measure_power** - Current electrical power, in watts.
* **meter_power.normal** - Accumulated normal-rate import energy.
* **meter_power.low** - Accumulated low-rate import energy.
* **meter_gas** - Accumulated gas reading.

## Pairing

In Homey, add a device from the **BeNext** app and select **P1 Dongle**. Put the device into inclusion mode as follows:

Press and hold the button on your P1 Dongle for three seconds, then release it to include the device.

Keep the device near Homey during inclusion. For battery-powered models, use a fresh battery and wake the device when Homey asks. Follow the on-screen pairing prompts if they differ from the short summary here.

## Behavior and limitations

The driver maps Z-Wave meter channels to normal-rate import energy, low-rate import energy, and gas. It also exposes live power. The three polling settings are in seconds; zero disables polling. Separate P1 solar-export readings are not exposed. See the [P1 setup discussion](https://community.homey.app/t/benext-p1-dongle/41339) and the [export-reading question](https://community.homey.app/t/benext-p1-dongle-rapportage-teruglevering/80211) for historical context.

## Settings

These are the setting defaults in the app source. For the Built-in Dimmer and Energy Switch+, the app reads supported configuration values from the device once and displays those values when it can. Other battery-powered settings may wait for a wake-up; follow the note above.

### Enable HW pullup

**Setting ID:** hw_pullup

**Default:** Off.

It is possible to provide a pullup to your smart meter.

### Default Baud rate

**Setting ID:** baud_rate

**Default:** 115200 (DSMR 4.0).

The baud rate is the communication speed between the P1 dongle and the meter. The source hint suggests 9600 for Kamstrup and Iskra, and 115200 for Kaifa and Landis+Gyr. Choices: 1152 = 115200 (DSMR 4.0); 96 = 9600 (DMSR 2.2, as written in the app label; the standard acronym is DSMR).

### Poll interval channel 1

**Setting ID:** poll_interval_channel_1

**Default:** 36000.

Seconds between requests for a status update; 0 disables polling. Allowed range: 0 to 86,400 seconds.

### Poll interval channel 2

**Setting ID:** poll_interval_channel_2

**Default:** 36000.

Seconds between requests for a status update; 0 disables polling. Allowed range: 0 to 86,400 seconds. Note: the source helper text says 3,600 seconds, but the configured default is 36,000 seconds (10 hours).

### Poll interval channel 3

**Setting ID:** poll_interval_channel_3

**Default:** 36000.

Seconds between requests for a status update; 0 disables polling. Allowed range: 0 to 86,400 seconds. Note: the source helper text says 3,600 seconds, but the configured default is 36,000 seconds (10 hours).

All three polling settings default to 36,000 seconds (10 hours). Their source help text still says 3,600 seconds, so the configured value is the accurate default; the stale helper text is not.


## Related pages

* [All devices](../Devices)
* [Flow examples](../Flow-Examples)
* [Troubleshooting](../Troubleshooting)
