# BeNext

This Wiki describes BeNext app version 1.5.0 (app ID eu.benext) and explains how to add its Z-Wave devices to Homey, configure them, and build reliable Flows. It covers the devices and Flow cards in the current app source; older forum posts may describe different behavior.

[Install BeNext](https://homey.app/a/eu.benext/) · [BeNext Community topic](https://community.homey.app/t/app-pro-benext-benext-devices-for-homey/76104) · [Report an issue](https://github.com/Qluster-IT/nl.qluster-it.BeNext/issues)

## I want to…

| Task | Go to |
| --- | --- |
| Install the app and add my first device | [Getting started](Getting-Started) |
| Set up people and RFID tags | [App settings](App-Settings#manage-people-and-tags) |
| Find the right device and its settings | [Devices](Devices) |
| See every supported BeNext Flow card | [Flows](Flows) |
| Build a working example | [Flow examples](Flow-Examples) |
| Fix pairing, readings, or tag problems | [Troubleshooting](Troubleshooting) |

## What the app supports

BeNext connects compatible Z-Wave devices to Homey. The current source contains 11 device types: Alarm Sound, Built-in Dimmer, Energy Switch+, Heating Control, MoLiTe Sensor, P1 Dongle, Panic Button, Plug-in Dimmer, Scene Controller, Tag Reader (500), and Window/Door Sensor. Each device page describes its controls, readings, pairing steps, and every setting.

The app's dedicated Flow cards are event and status cards for the MoLiTe Sensor, Panic Button, Scene Controller, Tag Reader (500), and Window/Door Sensor. Devices without a BeNext-specific Flow card can still provide their listed Homey capabilities to other Homey Flows.

## Before you start

You need a Homey with Z-Wave support and a compatible BeNext device. The app manifest declares Homey compatibility from version 5.0.0. Check the device page before pairing: battery-powered devices may need to be woken before Homey can apply a setting.

[Read the setup steps](Getting-Started) or [browse all devices](Devices).