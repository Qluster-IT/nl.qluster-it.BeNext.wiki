# App settings

Open Homey **Settings → Apps → BeNext** to manage app-wide people and Tag Reader data. These settings are separate from the Z-Wave configuration on an individual device. The page is implemented in [settings/index.html](https://github.com/Qluster-IT/nl.qluster-it.BeNext/blob/master/settings/index.html).

## Contents

* [Manage people and tags](#manage-people-and-tags)
* [Allow tag registration](#allow-tag-registration)
* [Event log](#event-log)
* [Tag Reader status](#tag-reader-status)
* [Advanced actions](#advanced-actions)

## Manage people and tags

The **Manage Users** table stores a Homey-side person record, the name shown in Tag Reader Flow tokens, its current home/away status, and the Tag IDs assigned to that person. A Tag ID is the app's number for a tag; it is not the tag's raw RFID value.

1. Scan a new tag while tag registration is allowed and the Tag Reader system is not armed. The app records the tag and confirms an ID to the reader.
2. Add a person, or edit the name on an existing row.
3. Select the tag ID or IDs that belong to that person.
4. Select **Save user settings**. Changes to names and tag assignments are not committed until you save.

**Add user** creates a new row using the next ID after the highest visible one. **X** removes the row from the page after confirmation; select **Save user settings** to commit the removal. A new person's status starts as unknown until a reader reports that person home or away. If no users are configured yet, scan and register a tag first, then add a person and assign the resulting tag.

## Allow tag registration

The **Advanced Settings** section shows whether new tags may be registered. Select **Toggle tag registration on/off** to change it. Registration starts off if no setting has been saved. Even when enabled, the reader only accepts a new tag while the app's system state is not armed.

This switch controls enrollment of previously unknown tags; it does not disable tags already assigned to people.

## Event log

The Event Log shows recent dates, event types, reader/device IDs, tag IDs, and people. It refreshes every 30 seconds and stores at most the latest 50 events. If it is empty, add and use a Tag Reader to create events. The app records home/away changes and tag-registration events; entries for an unknown or unassigned tag may not have a person name.

Select **Clear event log** to remove the stored history. Confirm the prompt to proceed.

## Tag Reader status

The **Devices** table is populated after a Tag Reader reports in. It shows the reader's ID, its last recorded reporting state, and the last update time. An empty table means the app has not yet received a report to list; it is not proof by itself that the device failed to pair.

## Advanced actions

* **Clear tags** removes every tag from Homey's tag cache. This is destructive: the confirmation explains that readers should be reset manually and tags/codes enrolled again. Do this only when you intend to rebuild the Tag Reader setup.
* **Toggle tag registration on/off** changes whether unknown tags may be enrolled, subject to the system-not-armed rule above.
* **Clear event log** removes the stored event history but leaves users and tags in place.

The user table, event log, and tag cache are app data; changing a device setting on a device page is a separate operation. For the complete device-specific options, see [Devices](Devices).