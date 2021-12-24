An anecdote about scope USB port using a Linux system.  Maybe untrue for other OS or ports.

The serial port inside the scope seems to time out or go to sleep.  This only seems to affect SCPI query commands.  If the port has been open for more than 10 seconds, then the response to a SCPI query is never received.  The result is everything works when the port is first opened, then it stops answering queries.  This times out and causes a serial exception.

This is odd, because everything works great in a terminal emulator.  Python serial tools miniterm can be run from command line.  Characters are sent ASAP at typing speed, so about 4-5 characters per second.

Every option in serial.Serial() was tried.  No combination of port config or handshaking or port flushing or buffer clearing seems to fix this.  The only things that worked:
1. Keep sending NUL or LF characters every few seconds.  This keeps the port active and, but it's not something to do in Jupyter Notebook.
2. close the port, open the port, wait 1-2 seconds, send the query, get the response, close the port.  This works, but it's a bit slow.
3. Send the query characters very slowly, at typing speed.  Baudrate is meaningless in the USB to serial interface.  Single characters are sent with a 200ms time delay.  Fortunately, most queries are less than 10 characters.

This project uses method #3. Problems appear to be inside the USB port of the instrument.  This work around seems reliable. The slow characters are only for the command part sent to the oscilloscope.  Data from the scope runs at full speed without any issues seen.
