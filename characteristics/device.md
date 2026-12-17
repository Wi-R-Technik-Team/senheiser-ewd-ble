# Device and firmware

Device identity, connection handling and firmware. The version characteristics are the standard BLE ones, the rest are in the Sennheiser base.

| Characteristic | UUID | Access | Type |
|---|---|---|---|
| Device ID | `63332007-0009-4960-A2E2-6BDD7FEDE649` | Read | Identifier |
| Close | `63332007-0007-4960-A2E2-6BDD7FEDE649` | Write | Control |
| Firmware Version | `00002A26-0000-1000-8000-00805F9B34FB` | Read | String |
| Software Version | `00002A28-0000-1000-8000-00805F9B34FB` | Read | String |
| DFU Control | `63332002-0001-4740-AD97-D2C49D28CAA7` | Write | Control |
| DFU Data | `63332002-0002-4740-AD97-D2C49D28CAA7` | Write | Byte array |

The device id also serves as the service identifier in the app. Close ends the connection cleanly. Firmware and software version are the standard BLE revision strings.

DFU control and DFU data drive the firmware update. They belong to the update flow only, not to normal operation.
