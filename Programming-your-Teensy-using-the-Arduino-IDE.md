# Setting up the Arduino IDE to talk to your Teensy

## Start up the Arduino IDE
### Update your boards and libraries if necessary. 

There is a Board Manager and Library Manager in the IDE, and the Arduino software will alert you if updates are present. You can also go to the **Tools=>Board=>Board Manager...** or the **SKetch=>Include Library=>Manage Library** and do this manually.

## Connect your Teensy to your computer.

**If you have already installed our software, make sure the 4 DIP switches are off. This will prevent any attack from occurring. **

> When you plug in your Teensy, a small pop-up window labeled "teensy" will appear, reminding you to "Press Button on Teensy to manually enter Program Mode."  Press the reset button.

You need to connect your Teensy to your computer with a micro-USB data cable. 

## Open up a sketch (Arduino program)

Once the Arduino code is  started - it will open up a sketch. It will remember the last sketch opened. But you can always open up an example, an existing sketch, or make a new one.

This sketch can be the example Blink code (Under File=>Examples=>01 Basics=>Blink), any examples in the Examples=>Teensy category, or the sample code we provide.

## Set up the IDE to know about the Teensy board

These steps are important, as it tells the Arduino IDE the type of board you are programming.

* Set the board type using **Tools=>Board=>Teensy LC**
* Set the USB profile using **Tools=>USB type=>"Serial + Keyboard + Mouse + Joystick"**
** If this is not done, then you may get program errors. For example *keyboard_leds* would be undefined.
* Go to **Tools=>Port** and select the port the Teensy is on. If this is not possible, then the computer does not see the Teensy. Ask for help.

## Compiling and flashing the Teensy

At this point, you should be ready to compile a program.  
* Press the checkmark icon on the Arduino IDE to "check" your code.
* If you have errors, ask for help.
* If you have no errors, click on the Arrow icon to upload your compiled code into the Teensy.
** You may have to press the reset button. 

At this point, your program will be running on the Teensy.

