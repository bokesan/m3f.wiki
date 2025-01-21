I've seen the following tags in the Hasselblad Makernote IFD:

#### 0x0005

This is the white balance setting. For "Custom", I don't know if/where the Kelvin value is stored.

#### 0x0007, 0x0008

Unknown. One signed 32-bit value.

#### 0x000F

Unknown. 10 32-bit values.

#### 0x0011, 0x0012

Unknown. One 32-bit value.

#### 0x0013

Contains the Raw quality and other things.

Two 32-bit values. Single bits and ranges of bits are used.
The second value divided by 512 is the quality (14 or 16 bit).

**To be continued...**
