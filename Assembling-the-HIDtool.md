
To get the HIDtool to work, you need to solder a DIP switch to your board. This will let you select one of 15 different payloads.

# The Goal

The goal is to attach 4 switches to an Arduino, so that it can read these switches and change behavior based on the value of the switches.

The easiest way is to use a 4-position DIP switch.

As a Teensy LC has 27 I/O pins, we have a choice where to collect the DIP switch. Physically, it is easy to use the digital I/O pins 12, 11, 10 and 9.

