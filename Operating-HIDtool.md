Once the tool is assembled and programmed, you can use the tool a few different ways

First of all, if all of the DIP switches are off - it does nothing. This is useful while programming and testing.

If all of the switches are on, the tool prints out a short list of the different payloads.
You open up a terminal window, and click in the window so it has the focus of the keyboard.
Set the DIP switches and plug in the HIDtool. It will print the list of payloads. On a Linux or MAC, it will print out the list. ON a Windows machine, you will get some errors for commands not found. But it does print the list.

Once you know which payload you want, set the switches. You can press the reset button, unplug and replug the HIDtool in, or simple wait - the program will read the new values of the switch and launch the designated attack.

The exploits are designed to provide a template and sample code, using a variety of different methods. 

# The DIP switches
The DIP switches are binary. Switches have binary values, i.e. 1, 2, 4 and 8. The values are added up to specify the desired payload. All switches up is 15. 

If the tool is assempled as per the instructions, the Arduino pin 12 is DIP switch 1, 11 is 2, 10 is 3, and 9 is switch 4 - which has the value of 8. So to get payload 10, you need DIP switches 2 (value 2) and 4 (value 8). These would the the Arduino pins 11 and 9. 


# Payloads - the number is the value of the DIP switches
* [0] - Do nothing
* [1] - Mouse Jiggle
* [2] - Prank
* [3] - Notebook [Windows]
* [4] - MYTHUMB\Myscript.bat [WIndows]
* [5] - Top [Linux]
* [6] - Terminal [MacOS]
* [7] - Powershell [Windows]
* [8] - Sleep & Top [Linux]
* [9] - Sleep and Notebook
* [15] - Print list

For more detailed information of the payloads, see [the payload page](https://github.com/anyconhhv/HIDtool/wiki/HIDtool-Payloads)