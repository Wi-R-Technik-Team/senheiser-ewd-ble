# Recording

Characteristics for the on device recording feature. These sit in the 63332004 family.

| Characteristic | UUID | Access | Type |
|---|---|---|---|
| Record Control Point | `63332004-0007-40D1-B99D-327BEA114EA4` | Write | Control opcode |
| Record Data | `63332004-0008-40D1-B99D-327BEA114EA4` | Read, Notify | Byte array |

A client writes an opcode to the control point and reads the answer on the data characteristic. The app parses the recording log as 6 byte blocks, each one a 4 byte integer followed by two single bytes.
