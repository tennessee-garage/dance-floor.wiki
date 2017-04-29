# Overview

This page details the physical components that make up a square

# Components

## Wood frame

The square is constructed from four 1" x 2" pine boards cut at 45deg angles on each end and held together with brads and glue.  There is a single cross bar of 1" x 2" pine that reaches corner to corner.  The boards have been routed at the corners to accommodate weight sensors, routed at an angle along the length to hold LED strips and a short 1" route at the bottom of each board to allow cabling to pass between squares

## Floor top

The floor top of each square is a 15" x 15" piece of p95 (clouded) acrylic.  The acrylic supports the dancers, presses against the weight sensors and diffuses the light from the LEDs

## LED Strips

There are four discrete 12V RGB LED strips along each side of the square, connected together with ribbon cable and connected to the ATTiny861 that controls them.  They are full color but the LEDs are not individually addressable.  Each square can only be a single color at any time.  There are a total of 60 LEDs between the four strips and draw a max current of around 1A at full white.

## Weight Sensors

There are four weight sensors per square, one at each corner.  Each sensor contains a pair of matched resistors (about 800 ohms each) one of which is variable in response to weight.  These are combined into a wheatstone bridge configuration to measure the effect of the weight applied.

## Square Controller

Each square has a small PCB to which the weight sensors and LEDs connect.  It consists of an ATTiny861 microcontroller which is responsible communication with the dance floor controller, setting the LEDs appropriately and returning weight values.  The LEDs are controlled via 3 PWM channels on the ATTiny861, which drive three MOSFET transistors.  The weight values are read via a differential analog to digital converter.

## Main Controller

The dance floor is controlled by a Beagle Bone Black board connected to the floor via two SPI interfaces (one for sending data, one for reading data).  The SPI logic levels are converted to RS-422 over cat5 to the dance floor then back to normal TTL logic levels.

## Cables

A three conductor set of 18 AWG wire runs through each row of 8 squares and connects to two trunks of 12 AWG wire for power transmission of 5V and 12V.  A second set of 5 conductor 26 AWG wire daisy chains to each square to carry data to and from each square to the main controller.

## Power

The dance floor is powered by one 5V/40A power supply and two 12V/40A power supplies.  The expected peak power draw from the 12V lights will be around 64-70A.  Peak power from the 5V electronics is expected to be below 20A.