# Getting started

Follow these steps once for each BeNext device.

## Contents

* [Before you start](#before-you-start)
* [Install BeNext](#install-benext)
* [Pair a device](#pair-a-device)
* [Check readings and settings](#check-readings-and-settings)
* [Make your first Flow](#make-your-first-flow)

## Before you start

* Use a Homey with Z-Wave support. BeNext's app manifest lists compatibility with Homey 5.0.0 and later.
* Keep the device and Homey close together for inclusion, then install the device in its intended location.
* Have the exact model name ready. The app supports 11 device types; a similar-looking model may use a different Z-Wave product ID.

## Install BeNext

1. Install [BeNext from the Homey App Store](https://homey.app/a/eu.benext/).
2. In Homey, open **Devices**, choose **Add device**, and select **BeNext**.
3. Choose the matching device type. See [Devices](Devices) if you are unsure which one to select.

## Pair a device

Put the device into Z-Wave inclusion mode using the instructions shown by Homey. The app's current pairing instructions are also listed on each device page, including the Alarm Sound, dimmers, Energy Switch+, Heating Control, MoLiTe Sensor, P1 Dongle, Panic Button, Scene Controller, Tag Reader (500), and Window/Door Sensor.

For example, the MoLiTe Sensor and Window/Door Sensor use the tamper button under the backplate; the Panic Button uses its SOS button; and the Scene Controller uses button 5. Follow the exact hold/release timing on the corresponding [device page](Devices), because it differs by model and generation.

If pairing fails, cancel the attempt in Homey, wake or reset the device only as described by its manufacturer, and retry close to Homey. Do not factory-reset a device unless you are ready to pair it again and restore its settings.

## Check readings and settings

After pairing, open the device card and check its controls and measurements. Battery devices may report only when they wake or when an event occurs, so an empty reading immediately after pairing does not always mean pairing failed.

Open the device's **Settings** to review its configuration. Values shown as defaults in this Wiki are the defaults in the app's current device definition. For older paired devices, the app reads supported configuration values from the device and displays those values instead of assuming they still match the defaults. Some battery devices apply saved settings only at their next wake-up; the relevant page explains how to wake each one.

## Make your first Flow

1. Create a Homey Flow and choose a BeNext event card as its **When** card.
2. Select the paired device and, if the card asks for values, set them.
3. Add a simple **Then** action, such as a Homey notification.
4. Save the Flow. Test it with the physical device and check the Flow timeline.

Try a complete [MoLiTe light-level example](Flow-Examples#example-light-level-notification) or [Tag Reader arrival example](Flow-Examples#example-tag-reader-arrival).

## Next steps

* [Set up people and tags](App-Settings#manage-people-and-tags)
* [Browse the device reference](Devices)
* [Explore Flow cards](Flows)