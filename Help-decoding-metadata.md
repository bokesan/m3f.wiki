There is still much information in Hasselblad raw files that is unknown. I need sample photos
of the following in particular:

- Converter and extension: If you own an adapter, converter, or extension ring with electronics,
  take one shot without the accessory and one using it.
- HTS: If you have an H5D or H6D and the HTS adapter, take a shot without shift or tilt
  and some with known amounts of shift and tilt. A screenshot of Phocus's "Capture Info" tab
  would also be helpful.
- GPS: If you have an X1D II, please take a shot with GPS enabled. Also, include a screenshot from
  Phocus, where the GPS info is displayed.
- IBIS: If you have an X2D, please take a shot with image stabilization disabled and one with it enabled.

Generally, when making sample shots, fix as many settings as possible. I.e., use fixed white
balance, M mode, and MF. Please make sure your camera and lenses have the latest firmware.

Please use the `.3FR` files straight out of the camera, not the `.fff` files created by Phocus.
Importing the images into Phocus strips some metadata or stores it differently.

There are several ways to let me analyze the images:

1. Put the full raw files where I can download them.
2. Install `m3f` and run it on each file with the `-A` option, redirecting
   the output to a file. E.g.:
   `m3f -A B0001234.3FR > B0001234.txt`
   Send me the text files.
3. Truncate the raw files. Usually, the metadata is in the first few kilobytes. Thus, sending me the
   first 64K of each file should be enough. On Unix/Linux, you can use head to do this:
   `head -c 65536 B0001234.3FR > B0001234.3FR.head`
   Then send me the truncated files.

In any case, include a description of what you changed in each shot in your email.
For example:

- B0001234: IBIS off
- B0001235: IBIS on
- B0001236: Changed lens: now HC 2.2/100 on XH Converter 0,8


Highest priority is the fields Phocus displays in the "Capture Info" tab because that
info is guaranteed to be present in the file. To decode it, I need samples. In most cases,
the output of `m3f --detail` or `exiftool -U -G3:1 ` is sufficient. hat it, you take sample shots
and use m3f or exiftool on them, redirecting the output to a text file (one file per image).
I just need a short explanation of what you were testing along with these text files.
