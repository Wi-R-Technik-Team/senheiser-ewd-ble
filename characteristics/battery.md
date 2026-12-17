# Battery

The receiver exposes the transmitter battery as three characteristics. The transmitter measures its own battery and reports it over the RF link to the receiver, the receiver hands it out over BLE.

| Characteristic | UUID | Access | Type |
|---|---|---|---|
| Level | `63332004-0002-40D1-B99D-327BEA114EA4` | Read | Integer, percent (0 to 100) |
| Charging | `63332004-0001-40D1-B99D-327BEA114EA4` | Read | Boolean |
| Runtime | `63332004-0003-40D1-B99D-327BEA114EA4` | Read | Integer, remaining minutes |

The level is the value the app shows on the dashboard. The runtime and the level together pick the unit the app displays.

The same three values are also in the receiver's advertising, so you can read the battery without ever connecting. The advertising is the better path because it does not take the single BLE slot that a phone may need. See [advertising.md](advertising.md) for the byte layout, and [esphome/ewd-battery.yaml](../esphome/ewd-battery.yaml) for a working reader.

Integers on the GATT read path are 4 bytes, little endian, unsigned.
