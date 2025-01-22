I've seen the following tags in the Hasselblad Makernote IFD:

| Tag (hex) | Content | Type | Size | Notes |
| :-------: | :------ | :--: | ---: | :---- |
| 0005 | White Balance | long | 1 | The White balance setting: Auto, Cloudy, Daylight, ... For "Custom", the Kelvin value and tint do not seem to be stored. |
| 0007 | unknown | slong | 1 | |
| 0008 | unknown | slong | 1 | Always 0? |
| 000F | unknown | long | 10 | |
| 0011 | unknown | long | 1 | |
| 0012 | unknown | long | 1 | |
| 0013 | Quality? | long | 2 | Contains the Raw quality and other things. Two 32-bit values. Single bits and ranges of bits are used. Bit 12 (0x1000) in the first value signifies HNNR. The second value divided by 512 is the quality (14 or 16 bit). |
| 0014 | unknown | long | 1 | Always 2? |
| 0015 | Model | ascii | * | Seems to be identical to standard TIFF Tag 0x0110. |
| 0016 | unknown | long | 1 | |
| 0017 | unknown | undefined | 17 | The second byte is 2 in MF, and 0x42 in AF mode. |
| 0018 | unknown | undefined | 17 | |
| 0019 | unknown | undefined | 512 | Often begins with the characters "GAIN" |
| 001E | unknown | long | 1 | Always 16? |
| 0030 | unknown | short | 2 | Always 0? |
| 0031 | unknown | short | 2 | Always 0? |
| 0033 | unknown | undefined | 17 | |
| 0036 | unknown | rational | 12 | Always contains the values 0.25, 0.00003051851, 1 repeated 4 times. |
| 0042 | unknown | undefined | 1024  | |
| 0045 | unknown | slong | 1 | Always 100? |
| 0046 | Gain?   | rational | 1 | On X1D, always ISO / 100. On X2D, 1.005 at ISO 64, ... |
| 0047 | Focus Point | short | 7 | Always 1, x-offset, y-offset, width, height, 0, 0 |
| 004A | Shutter Type | short | 1 | 0: leaf shutter, 1: electronic shutter |
| 004B | unknown | undefined | varies | |
| 0059 | Crop Mode | short | 5 | mode, x-offset, y-offset, width, height |
| 005A | unknown | undefined | 4096 | |
| 005B | Drive Mode | slong | 1 | 0: Single Shot, 1: Continuous, ... |
| 005C | Release Count | slong | 1 | Count within exposure or focus bracket sequence |
| 005D | unknown | slong | 1 | |
| 005E | unknown | short | 1 | Full Auto: 5E == 2, 5F == 0 |
| 005F | unknown | byte | 1 | except for Full Auto, inverse of 4A |
| 0060 | unknown | ascii | * | Looks like a serial number, e.g. "5EGZLBA00400SR" |
| 0061 | Lens Serial Number | ascii | * | |
| 0063 | Exact Exposure Time | rational | 1 | |
