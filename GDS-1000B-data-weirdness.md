Data out of the GDS-1000B is a bit odd and inconsistent.  The programming manual doesn't explain some things.  These have to be discovered by trial and error.

### RLE pixel run length:
The data is in 16 bit integer format.  These are **unisgned** and **little-endian**.  The project started with big-endian, but the RLE pixel count was much too big for a 800x480 screen.  Using little-endian conversion to integer fixed the RLE pixel count issue.

### Raw acquisition data:
The data is also 16 bit integer format.  These appear to be **signed** and **big-endian**.  This is different than the RLE count format.  The Normal ADC values stay between -128 (0xff80) and +127 (0x007f).  Large vertical offsets might push values outside this range.  A high offset might give invalid data.  Not sure.