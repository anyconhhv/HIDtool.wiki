
To get the HIDtool to work, you need to solder a DIP switch to your board. This will let you select one of 15 different payloads.

# The Goal

The goal is to attach 4 switches to an Arduino, so that it can read these switches and change behavior based on the value of the switches.

The easiest way is to use a 4-position DIP switch.

As a Teensy LC has 27 I/O pins, we have a choice where to collect the DIP switch. Physically, it is easy to use the digital I/O pins 12, 11, 10 and 9.

So one side of the DIP switch will be soldered together and connected to ground, and the other 4 sides are soldered to pins 9-12.

# Assemble steps

Here is the bottom of the board with the DIP switch near pins 9-12
![Bottom of board](https://github.com/anyconhhv/HIDtool/blob/master/doc/images/bottom.jpg)

Note the position of pins 12, 11, 10 1nd 9, as well as the ground pin in the middle of the edge.

I like having the DIP switch oriented the correct way, so I marked the side that will be connected to the ground pin with a Sharpie.

![Marked switch](https://github.com/anyconhhv/HIDtool/blob/master/doc/images/mark.jpg)

**Update: You may find it easier to bend the 4 pins into a straight line, and solder the wire to these pins. Alternately, you can bend the 4 pins over the wire before you solder them. If the final result lays flat, the device will look neater and it will sit better on the board.**

I stripped an inch of insulation from a wire and soldered it to one of the 4 pins/legs that will be connected to ground (the side that is marked with a Sharpie)
![Solder one wire](https://github.com/anyconhhv/HIDtool/blob/master/doc/images/solder1.jpg)

Then bend the wire you soldered and the other 3 pins over the bare wire, and then solder all four of these legs to the wire. Make sure you have extra wire at the end.

![Solder the other legs](https://github.com/anyconhhv/HIDtool/blob/master/doc/images/solder2.jpg)

It doesn't have to be a good solder job.

Before you solder the DIP switch to the board, it's a good idea to use a multimeter to test the connection.

The next thing to do is to place a piece of electrician's tape to the bottom of the switch to prevent shorts:
![Tape on bottom of board](https://github.com/anyconhhv/HIDtool/blob/master/doc/images/tape.jpg)

Then trim the tape to be flush with the bottom of the switch. This picture only shows one edge trimmed, but you should trim all of the edges.

![Trim tape](https://github.com/anyconhhv/HIDtool/blob/master/doc/images/trim.jpg)

Now insert the bare wire into the ground hole in preparation for the final soldering. The diagram shows untrimmed tape, but trust me - you want to trim the tape flush. Make sure you are inserting this wire into the correct hole, and on the bottom of the board (where there are no components).

![One wire in](https://github.com/anyconhhv/HIDtool/blob/master/doc/images/wire1.jpg)

Now place the other 4 pins of the DIP switch into holes 12, 11, 10 and 9, as shown in this picture.
This placement is **important** because it's harder to fix mistakes.

![Rest of switch in place](https://github.com/anyconhhv/HIDtool/blob/master/doc/images/wire2.jpg)

**> Once this is done, ask someone at the workshop to double-check your work. **

Then, when all is copacetic, solder the 5 wires:

![Final solder](https://github.com/anyconhhv/HIDtool/blob/master/doc/images/done_solder.jpg)

At this point - trim the long wire. Your HIDtool should look like this

![Final view](https://github.com/anyconhhv/HIDtool/blob/master/doc/images/final.jpg)


You should be ready to upload your custom firmware


