# Audio and control

Characteristics for the audio path and the device controls. These sit in the 63332003 family, plus two in the 63332004 family. Integers are 4 bytes, little endian, unsigned. Booleans are a single byte.

| Characteristic | UUID | Access | Type |
|---|---|---|---|
| Gain | `63332003-0003-4F26-B80E-1DF3F4ACE12B` | Read, Write | Integer |
| AF Out / Cable Emulation | `63332003-0004-4F26-B80E-1DF3F4ACE12B` | Read, Write | Integer |
| Output Level | `63332003-000D-4F26-B80E-1DF3F4ACE12B` | Read, Write | Integer |
| Mute Lock | `63332003-0006-4F26-B80E-1DF3F4ACE12B` | Read, Write | Boolean |
| Key Lock | `63332003-0005-4F26-B80E-1DF3F4ACE12B` | Read, Write | Boolean |
| Link Name | `63332003-0001-4F26-B80E-1DF3F4ACE12B` | Write | String |
| Phantom Power | `63332004-0006-40D1-B99D-327BEA114EA4` | Write | Boolean |
| Low Cut | `63332004-000A-40D1-B99D-327BEA114EA4` | Read, Write | Integer |

Gain and output level set the levels on the receiver. Mute lock and key lock disable the switches and keys on the device. Link name writes the name and color shown for a link. Phantom power and low cut apply to the SKP input.

The write characteristics change live settings on a receiver that may be in use. Treat them as read only unless you have a reason not to.
