# Advertising

The receiver puts its live monitoring data into the BLE advertising: channel, RX status, firmware version, transmitter battery and status. A reader never has to connect or pair, it just scans and parses the manufacturer data. This is the lightest way to read state that is present here, the battery level among it.

## Layout

The app parses fixed absolute offsets in the raw scan record. The layout is fixed by the firmware.

| Byte (absolute) | Meaning |
|---|---|
| 0 to 2 | Flags AD, usually `02 01 06` |
| 3 | Length of the manufacturer AD |
| 4 | `0xFF`, manufacturer specific data |
| 5 to 6 | Company id, little endian, `0x0494` (1172) |
| 7 | Device type, `2` for the EW-D EM receiver |
| 8 | Payload type (monitoring, bonding, DFU, sync) |
| 9 | Service adapter id / BLE interface |
| 16 | Channel |
| 17 | RX status bitfield |
| 18 to 20 | RX firmware version: main, major, minor |
| 21 | Transmitter battery level in percent |
| 22 to 23 | Transmitter runtime in minutes, little endian |
| 24 | Transmitter status bitfield |
| 34 to 39 | Further transmitter values (capsule, RF power, versions) |

## RX status bitfield (byte 17)

Bits 0 to 7: mute lock, key lock, RF link, audio clip, audio mute, menu editing, firmware corrupt, live TX view.

## TX status bitfield (byte 24)

Bit 2 is battery type, bit 3 is charging (on or off). The other bits are further transmitter flags.

## Reading from the manufacturer data

Tools such as ESPHome hand you the manufacturer data with the two company id bytes removed, so the manufacturer block starts at absolute offset 7. The index in the manufacturer data is the absolute offset minus 7.

| Value | Absolute offset | Manufacturer data index |
|---|---|---|
| Device type (EM = 2) | 7 | 0 |
| Payload type | 8 | 1 |
| Battery level in percent | 21 | 14 |
| Runtime in minutes, little endian | 22 to 23 | 15 to 16 |
| TX status bitfield | 24 | 17 |

This index math assumes the Flags AD is exactly 3 bytes and the manufacturer block follows directly. That is the standard layout and matches the parser. If a device advertises a different AD order, the offsets shift accordingly and need adjusting.

## Multiple receivers

Each receiver has its own MAC address and sends its own advertising. A reader tells them apart by the MAC. Read the MAC addresses once with nRF Connect.
