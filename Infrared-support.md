Lately I've been trying to enable infrared (IR) support in the ProMini-Pack library.  A log of my efforts can be found in this [issue](https://github.com/adamgreen/MiP_ProMini-Pack/issues/10).

MiP is able to detect other MiPs and pass a unique identification number.  MiP is also able to switch into a mode that allows it to be controlled via IR however the IR command list is unknown.  Deciphering the IR commands to drive MiP will be a later experiment.

According to WowWee's documentation, MiP is able to transmit two to four bytes of data to another MiP.  While much of the support for the feature is implemented, it still needs debugging.