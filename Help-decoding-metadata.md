There is still much information in Hasselblad raw files that is unknown.

Please use `.3FR` files straight out of the camera. While `.fff` files are very similar,
there are still some differences and thus `.3FR` is the better format for decoding the camera metadata.

Highest priority is the fields Phocus displays in the "Capture Info" tab because that
info is guaranteed to be present in the file. To decode it, I need samples. In most cases,
the output of `m3f --detail` or `exiftool -U -G3:1 ` is sufficient. hat it, you take sample shots
and use m3f or exiftool on them, redirecting the output to a text file (one file per image).
I just need a short explanation of what you were testing along with these text files.

Generally, when making sample shots, fix as many settings as possible. I.e. use fixed white
balance, M mode, and MF. Also, make sure your camera and lenses have the latest firmware.

Converter and extension: If you own an adapter, converter, or extension ring with electronics,
take one shot without the accessory and one using it.

HTS: If you have an H5D or H6D and the HTS adapter, take a shot without shift or tilt
and some with known amounts of shift and tilt. A screenshot of the "Capture Info" tab
from Phocus would also be helpful.

GPS: If you have an X1D II, please take a shot with GPS enabled. Also, include a screenshot from
Phocus, where the GPS info is displayed.

IBIS: If you have an X2D, please take a shot with image stabilization disabled and one with it enabled.
