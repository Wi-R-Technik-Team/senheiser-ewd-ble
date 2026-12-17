# Sync

Characteristics used when the receiver syncs settings to a transmitter. These sit in the 63332000 family.

| Characteristic | UUID | Access | Type |
|---|---|---|---|
| Sync State | `63332000-0002-482C-A712-AF8716C1F4D2` | Read | Integer |
| Sync Data | `63332000-0001-482C-A712-AF8716C1F4D2` | Read, Write | Byte array |
| Sync Data (unencrypted) | `63332000-0003-482C-A712-AF8716C1F4D2` | Read | Byte array |

The sync state reports where a running sync stands. The sync data characteristics carry the payload that is pushed to the transmitter. The app reads an unencrypted copy of the sync data from `0003`.
