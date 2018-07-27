Lately I've been trying to enable infrared (IR) support in the ProMini-Pack library.  A log of my efforts can be found in this [issue](https://github.com/adamgreen/MiP_ProMini-Pack/issues/10).

MiP is able to detect other MiPs and pass a unique identification number.  MiP is also able to switch into a mode that allows it to be controlled via IR however the IR command list is unknown.  Deciphering the IR commands to drive MiP will be a later experiment.

According to WowWee's documentation, MiP is able to transmit codes of two to four bytes in length to another MiP.  So far, the code for shooting, as used by the Battle game in the iPhone app, has been recorded.  That code is { 0x00, 0x00, 0xE8, 0x08 }.  Other codes may exist and will require comparison on between the sending and receiving MiPs to ensure they are valid.  Another experiment due up is to determine whether MiP can transmit raw data using the IR dongle code transmission mechanism.

## Bench testing
I connected a pair of MiP's to my workstation using the ProMini Pack and placed an Arduino-based IR recorder/decoder nearby.  The placement of the Arduino allowed me to verify that the sending MiP was sending an IR stream I expected.  Ensuring that the IR stream was right, I could then work on making sure that the receiving MiP was transmitting the correct data to the ProMini Pack via UART.

![Bench test layout for testing IR support.](https://github.com/Tiogaplanet/Experimenting-with-the-MiP/raw/master/images/IMG-1825.JPG)

## Timings
While implementing the IR support in the Arduino library I recording plenty of IR timing samples.

The header appears to be 6700&mu;s and other significant values are 900&mu;s, 800&mu;s and 3400&mu;s.  Tuple <900,800> represents a 0 bit and tuple <3400,800> represents a 1 bit.

This is an example of a typical recording of MiP in the "Battle" mode of the iPhone app.

```
6796	916	884	920	
884	920	876	3444	
820	1012	792	984	
840	964	840	964	
788	1012	792	1012	
792	1012	792	3500	
792	1012	792	1012	
792	1012	792	984	
816	988	840	960	
844	960	816	3456	
840	988	816	988	
792	1012	788	1012	
792	1012	792	1012	
792	984	816	3504	
792	1012	792	984	
844	960	840	964	
792
```

This is a capture of a shot from the right side of the iPhone app display.

```
6732	956	844	988	
816	956	848	1012	
792	984	792	956	
844	1016	788	1016	
788	1012	792	956	
848	984	816	960	
848	956	816	960	
844	988	816	956	
848	3448	848	3452	
844	3448	876	928	
844	3476	848	932	
844	956	848	956	
844	960	844	1040	
764	972	832	956	
844	3480	816	1016	
788	960	844	956	
848
```

This is a capture of a shot from the left side of the iPhone app display.

```
6756	960	840	964	
840	964	840	960	
792	988	840	960	
844	960	840	964	
840	964	840	964	
840	964	840	936	
840	964	840	960	
844	960	840	964	
844	3452	840	3456	
844	3452	840	964	
840	3456	840	964	
840	964	840	964	
840	964	840	960	
844	960	844	932	
844	3480	844	932	
840	964	840	964	
840
```
## Valid codes
Through a lot of trial and error, the following codes were found to be valid.

```
Two usable bytes:   { 0xNN, 0xNN }
Three usable bytes: { 0x00-0x03, 0xNN, 0xNN } or { 0xNN, 0xNN, 0xFF }
Four usable bytes:  { 0xNN, 0xNN, 0xFF, 0xFF } or { 0x00-0x03, 0x00-0x03, !0xFF, !0xFF }
```
## References
* [IR remote control decoder using Arduino](https://www.maxphi.com/ir-remote-control-decoder-using-arduino)
* [Infrared remote control protocols](http://irq5.io/2012/07/27/infrared-remote-control-protocols-part-1/)
* [Receiving and decoding IR](https://learn.adafruit.com/using-an-infrared-library/hardware-needed)
* [Putty: Simple trick to log all session output by default](https://www.viktorious.nl/2013/01/14/putty-log-all-session-output/)