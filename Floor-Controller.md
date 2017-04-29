## Overview

The dance floor is controlled by a [Beagle Bone Black](https://beagleboard.org/black-wireless) board.

## Communications

The Beagle Bone is connected to the floor via two SPI interfaces (one for sending data, one for reading data).  The SPI logic levels are converted to RS-422 over cat5 to the dance floor then back to normal TTL logic levels.