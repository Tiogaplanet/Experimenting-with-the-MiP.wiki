Lately I've been trying to enable infrared (IR) support in the ProMini-Pack library.  A log of my efforts can be found in this [issue](https://github.com/adamgreen/MiP_ProMini-Pack/issues/10).

MiP is able to detect other MiPs and pass a unique identification number.  MiP is also able to switch into a mode that allows it to be controlled via IR however the IR command list is unknown.  Deciphering the IR commands to drive MiP will be a later experiment.

According to WowWee's documentation, MiP is able to transmit two to four bytes of data to another MiP.  While much of the support for the feature is implemented, it still needs debugging.  Sending two bytes appears to work fine but sending three and four bytes causes unexpected results to appear at the receiving end for certain values.

## References
* [IR remote control decoder using Arduino](https://www.maxphi.com/ir-remote-control-decoder-using-arduino)
* [Infrared remote control protocols](http://irq5.io/2012/07/27/infrared-remote-control-protocols-part-1/)
* [Receiving and decoding IR](https://learn.adafruit.com/using-an-infrared-library/hardware-needed)