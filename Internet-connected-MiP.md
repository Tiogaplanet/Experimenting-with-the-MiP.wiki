This is the project I've wanted to do most of all but first I needed to understand how MiP works and what it takes to program it.  Earlier I performed a simple experiment to enable MiP to [send an email](https://github.com/Tiogaplanet/Experimenting-with-the-MiP/wiki/MiP-can-email) but I really wanted a robust and persistent connection to the Internet. I now feel confident that I can port the ProMini Pack library to a compatible D1 mini.  I have ordered five of these boards from Amazon.

![Top and bottom views of a D1 mini clone.](https://github.com/Tiogaplanet/Experimenting-with-the-MiP/raw/master/images/26B70A62-E427-4250-B28E-72B12C0DE296.jpeg)

## First steps

1. Physical connection between D1 mini and MiP.
2. Change ProMini Pack's serial read and write mechanism to support the D1 mini. 

## References
[Wemos D1 mini V3.0.0 schematic](https://wiki.wemos.cc/_media/products:d1:sch_d1_mini_v3.0.0.pdf)
[OTA Updates](https://github.com/esp8266/Arduino/tree/master/doc/ota_updates)