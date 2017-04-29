## Overview

The floor controller communicates with each floor tile via SPI.  The controller treats the floor as a single RGB LED strip of 64 lights and sends data for the entire floor every time it communicates.

## Data Format

### RGB Values (to floor)

The floor tiles have 10bit resolution for each color in the RGB strips they control.  This means 30bits total are needed to set the color for a square, or 4 bytes (with two bits left over).  The layout is:

    From master to slave
    byte | 0               1               2               3
    bit  | 7 6 5 4 3 2 1 0 7 6 5 4 3 2 1 0 7 6 5 4 3 2 1 0 7 6 5 4 3 2 1 0
    data | U U R R R R R R R R R R G G G G G G G G G G B B B B B B B B B B
    
    Byte 0
    U[7:6] - Unused bits
    R[5:0] - Top 6 red value bits
    
    Byte 1
    R[7:4] - Bottom 4 red value bits
    G[3:0] - Top 4 green value bits
    
    Byte 2
    G[7:2] - Bottom 6 green value bits
    B[2:0] - Top 2 blue value bits
    
    Byte 3
    B[7:0] - Bottom 8 blue value bits

### Weight values (from floor)

The weight values are 10bit so occupy two bytes of the response.  Since the response is sent as the data is read, it must have the same number of bytes as the input data, so 4 bytes total:

    From slave to master
    byte | 0               1               2               3
    bit  | 7 6 5 4 3 2 1 0 7 6 5 4 3 2 1 0 7 6 5 4 3 2 1 0 7 6 5 4 3 2 1 0
    data | U U U U U U U U U U U U U U U U U U U U U U W W W W W W W W W W
    
    Byte 0 - Unused
    Byte 1 - Unused
    
    Byte 2
    U[7:2] - Unused bits
    W[2:0] - Top 2 weight value bits
    
    Byte 3
    B[7:0] - Bottom 8 weight value bits