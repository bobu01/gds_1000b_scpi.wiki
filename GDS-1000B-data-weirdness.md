Data out of the GDS-1000B is a bit odd and inconsistent.  The programming manual doesn't explain some things.  These have to be discovered by trial and error.

### RLE pixel run length:
The data is in a 16 bit integer format.  Two binary bytes are converted using int.from.bytes() with **unsigned** and **little-endian** options.  Initial try was using big-endian, but the RLE pixel count was too big for a 800x480 screen.  Using little-endian conversion to integer fixed the RLE pixel count issue.

### Raw acquisition data:
The data is also in a 16 bit integer format.  These appear to be **signed** and **big-endian**.  This is different than the RLE count format.  The Normal ADC values stay between -128 (0xff80) and +127 (0x007f).  Large vertical offsets might push values outside this range.  A high offset might give invalid data.  Not sure.

### Data blocks:
Data blocks above start with b'#'.  Then there's an ASCII number.  That number is the character count of the block length digits as ASCII numbers.  The programming manual explains this well.
1. find the b'#'
2. get the next character.  It's the number of characters in the block length, usually 5 or 6.  byte to string to integer.
3. get the block length digits.  byte to string to integer.  This is a count of bytes in the coming block.  Usually it is 50k-100k. integer divide the byte length by the bytes per data element.
4. get the data block elements.  Stop at end of the specified length.

Binary data over serial is always a bit strange, since EOF character might be found inside the byte block.  There are better formats for sending binary as an ASCII stream.  (GW Instek could have used base64 or even xmodem for this!)