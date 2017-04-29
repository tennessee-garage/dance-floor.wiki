## Overview

The main controller will communicate with the floor via SPI.  The TTL logic levels will be converted to RS-422 over cat5 so that the controller can be placed at a further distance from the floor than normal TTL signaling would allow.  The application note "[Extending the SPI bus for
long-distance communication](http://www.ti.com/lit/an/slyt441/slyt441.pdf)" from Texas Instruments was used as a guide for this method.

## PCB

![Top](https://644db4de3505c40a0444-327723bce298e3ff5813fb42baeefbaa.ssl.cf1.rackcdn.com/27956bf88d66762a45d47f54fe59af51.png)
![Bottom](https://644db4de3505c40a0444-327723bce298e3ff5813fb42baeefbaa.ssl.cf1.rackcdn.com/5f14c298457a80aecca220758169b816.png)

This design is saved as a project on [OshPark](https://oshpark.com/shared_projects/d0hwqODJ)