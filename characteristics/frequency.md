# Frequency

Characteristics for the carrier frequency and the tuning range. These sit in the 63332007 family. Frequencies are in kHz.

| Characteristic | UUID | Access | Type |
|---|---|---|---|
| Carrier Frequency | `63332007-0006-4960-A2E2-6BDD7FEDE649` | Read, Write | Integer array |
| Frequency Variant | `63332007-0001-4960-A2E2-6BDD7FEDE649` | Read | Integer |
| Frequency Range | `63332007-0002-4960-A2E2-6BDD7FEDE649` and following | Read | Integer |

The carrier frequency holds the active frequency per link. The frequency variant is the band of the device. The frequency range is read from the characteristics `0002` to `0005` of the 63332007 family, which carry the bounds of the allowed range.

Writing the carrier frequency retunes a link. Do not write it on a receiver that is in use.
