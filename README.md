# Sennheiser EW-D BLE

Unofficial documentation for the Bluetooth Low Energy protocol of the Sennheiser EW-D series. The receivers have no network port and no open interface, BLE is the only data path, the same one the Smart Assist app uses. This repository writes that protocol down: the advertising layout and the GATT characteristics for reading and writing device state.

This describes the protocol as used by the EW-D Smart Assist app, version 2.4.2. Some parts may be incomplete or not work in every case.

> **Note:** Work in progress. If you want to help, open an [Issue](https://github.com/Wi-R-Technik-Team/senheiser-ewd-ble/issues) or [Pull Request](https://github.com/Wi-R-Technik-Team/senheiser-ewd-ble/pulls).

This project is not affiliated with Sennheiser. It documents the protocol for interoperability with your own devices.

## Devices

* EW-D EM is the rack receiver. It holds the BLE connection and sends the advertising with the monitoring data.
* EW-D SKM-S is the handheld transmitter. Its state travels over the RF link to the receiver and from there over BLE.

Each receiver is its own BLE device with its own MAC address and sends its own advertising.

## Basics

There are two ways to read device state.

* **Advertising**, passive. The receiver puts its live monitoring data into the BLE advertising. A reader only scans, it never connects, so it does not disturb a phone that is already paired. See [advertising.md](characteristics/advertising.md).
* **GATT**, connected. Each value is a characteristic that is read or written over a connection. The app uses generic read and write calls that take the characteristic UUID and a result type. There is no encryption on the read path, values come straight from the characteristic.

### Data types

The app decodes a characteristic by result type.

| Result type | Format |
|---|---|
| String | Bytes as a UTF string |
| Boolean | Byte 0 |
| Integer | 4 bytes, little endian, unsigned, offset 0 |
| Integer array (signed) | 4 byte blocks, signed |
| Integer array (unsigned) | 4 byte blocks, unsigned |
| Control characteristic | 3 times int32, little endian |
| FWU control characteristic | int32, int32, short, short, little endian |

There is no standard Battery Service (`0x180F`). The UUIDs belong to the Sennheiser base. EW-D uses the families 63332000, 63332002, 63332003, 63332004 and 63332007.

## Characteristics

* [Battery](characteristics/battery.md): level, charging and runtime.
* [Audio and control](characteristics/audio.md): gain, output level, mute lock, key lock, phantom power, low cut, link name.
* [Frequency](characteristics/frequency.md): carrier frequency, variant, range.
* [Sync](characteristics/sync.md): sync state and data.
* [Recording](characteristics/recording.md): the on device recording feature.
* [Device and firmware](characteristics/device.md): device id, close, versions, DFU.

The [advertising](characteristics/advertising.md) carries a read only copy of much of the monitoring state, battery included, with no connection needed.

## Reading it yourself

With nRF Connect, best on a phone:

1. Close the Smart Assist app.
2. Find the receiver in the scan, note its MAC address.
3. Open a characteristic over a connection, or open the raw advertising and read the manufacturer data with company id `0x0494`.
4. Change something on the device and watch the value follow.

## Examples

* [esphome/ewd-battery.yaml](esphome/ewd-battery.yaml): reads the battery level of two receivers passively from the advertising and forwards it over HTTP. A small, self contained example of using the protocol.

## Note

Read only is the safe default. The receivers are live gear, so do not write to characteristics, change channels, mute, gain or firmware over this path unless you know what you are doing.
