# Troubleshooting

Check the symptom that best matches what you see. If the steps do not help, include the device model, Homey model/software version, app version, and a Homey diagnostic report when asking for support. Do not post RFID values, access codes, or other private identifiers.

## Contents

* [Pairing does not finish](#pairing-does-not-finish)
* [A battery device has stale settings or readings](#a-battery-device-has-stale-settings-or-readings)
* [A Tag Reader does not enroll or identify a tag](#a-tag-reader-does-not-enroll-or-identify-a-tag)
* [MoLiTe light Flow does not run](#molite-light-flow-does-not-run)
* [P1 Dongle has no readings](#p1-dongle-has-no-readings)
* [Heating Control does not update](#heating-control-does-not-update)
* [Get help and historical discussions](#get-help-and-historical-discussions)

## Pairing does not finish

1. Confirm that the device is supported and choose the matching BeNext driver in Homey.
2. Follow the exact inclusion steps on the [device page](Devices); each model uses a different button or tamper switch.
3. Retry close to Homey, then move the device to its intended location after pairing.
4. For a battery device, wake it as described on its device page. Avoid factory reset unless you are ready to pair and configure it again.

If the device is already paired but not responding, check its battery and Z-Wave path before removing it. An old forum post is not a diagnosis of a current device or app version.

## A battery device has stale settings or readings

Some devices sleep to save battery. A setting marked as saved at the next wake-up will not take effect until the device wakes and receives the configuration. The MoLiTe Sensor settings describe a four-second tamper-button wake-up; the Panic Button's settings describe a four-second SOS-button wake-up; the Scene Controller's settings describe holding a button for 18 seconds. Check the specific [device page](Devices) before waking another model.

## A Tag Reader does not enroll or identify a tag

1. In Homey **Settings → Apps → BeNext**, turn on tag registration.
2. Check that the Tag Reader's system state is not armed. Unknown tags are accepted only while registration is enabled and the system is disarmed.
3. Scan the tag, then add or select a person in **Manage Users**, assign the tag ID, and save.
4. To identify a person on a later scan, make sure that tag ID is still assigned to the person.

A registered tag is not automatically associated with a person. See [App settings](App-Settings#manage-people-and-tags). Do not clear the tag cache as a routine repair; it requires rebuilding tag enrollment.

## MoLiTe light Flow does not run

The light-level cards use percentage readings in 10% steps, not lux. They run when the device reports a changed reading; threshold cards need a previous reading and a crossing of the selected boundary. Wake the sensor and wait for its next report, then check the current light-level capability. See [MoLiTe Sensor](Devices-MoLiTe-Sensor).

## P1 Dongle has no readings

1. Check that the dongle is connected to the meter's P1 port and that the baud-rate option matches the meter. The app's setting hint lists common rates: 9600 for Kamstrup/Iskra and 115200 for Kaifa/Landis+Gyr.
2. Leave **Enable HW pullup** off unless your meter requires the dongle to provide a pull-up.
3. Check each channel's poll interval; 0 disables polling. The current setting value defaults to 36,000 seconds (10 hours), even though its hint text incorrectly says 3,600 seconds.
4. Check whether the meter is sending data and the dongle is reachable in Homey's Z-Wave tools.

A [2021 community discussion](https://community.homey.app/t/benext-p1-dongle/41339) reports that one user's no-data problem stopped after a BeNext firmware update. That is a historical user report, not a guaranteed fix; verify the dongle firmware with the manufacturer. The current P1 driver exposes import readings and gas, not separate solar-export readings. See [P1 Dongle](Devices-P1-Dongle).

## Heating Control does not update

The Heating Control communicates with an OpenTherm thermostat through Z-Wave. Check the thermostat wiring and device status first. Target temperature is an absolute temperature calculated from the thermostat's Heating 1 reference and a Z-Wave override. The app polls the setpoint every five minutes as a fallback; a stale value may take time to refresh.

Review the four device settings and retry only after confirming the hardware is connected. If the setpoint still cannot be changed, use the app's [support topic](https://community.homey.app/t/app-pro-benext-benext-devices-for-homey/76104) and provide a diagnostic report. Old error logs and code samples in that thread predate the current Heating Control implementation.

## Get help and historical discussions

* [BeNext app topic](https://community.homey.app/t/app-pro-benext-benext-devices-for-homey/76104) — current community discussion. The thread includes changes and reports from different app versions; use this Wiki and the current source for present behavior.
* [Report a bug or request a feature](https://github.com/Qluster-IT/nl.qluster-it.BeNext/issues).
* [P1 Dongle setup discussion](https://community.homey.app/t/benext-p1-dongle/41339) and [P1 export question](https://community.homey.app/t/benext-p1-dongle-rapportage-teruglevering/80211) — historical references; the current driver source determines what is exposed.
* [Tag Reader reliability discussion](https://community.homey.app/t/benext-tag-reader-500/3000) — a 2018 report, not a statement about current firmware or app support.
* [Tag enrollment question](https://community.homey.app/t/benext-tag-reader-500-tag-toevoegen/30891) — an older question; current tag enrollment steps are in [App settings](App-Settings#manage-people-and-tags).
* [Historical RFID and Heimdall discussion](https://community.homey.app/t/acces-control-heimdall-and-homey/3159) — an idea exchange, not verified current integration instructions. BeNext exposes Homey Flow events that you may connect to other installed apps, but this Wiki does not promise a direct Heimdall integration.