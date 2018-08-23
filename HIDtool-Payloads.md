This is a detailed description of the payloads in the software. This will give you an idea of the types of operations the tool can perform, and provides a template your you to write your own payload. Or you can modify the existing payload.

These particular payloads were chosen to demonstrate a variety of methods which can be adapted.

In general, the LED turns on when a payload is executing, and turns off when done.

## [0] - Do nothing

This payload does nothing. It's useful when you are writing or experimenting with the payloads, and want to leave HIDtool plugged into your computer.


## [1] - Mouse Jiggle

This payload moves the mouse a little, every few minutes. This will prevent a computer from going to sleep and locking the screen. This is useful if you wish to acquire a computer and with to transport it without the screen locking. This can be useful for forensic purposes. It can also be used to violate security policies about unattended computers.

This should work for any operating system.

## [2] - Prank

This payload is useful for April Fools, and general havoc around the office.

This payload moves the mouse randomly, and occasionally presses the CAPSLOCK function. It then delays 5 to 30 seconds and repeats.

This should work for any operating system.

## [3] - Notebook [Windows]

This payload executes the Notepad application and writes inside it "You have been hacked!"

Windows only. This will repeat, so if left it, it will fill up the screen with multiple windows.

## [4] - MYTHUMB\Myscript.bat [Windows]

This program will look for the external thumb drive "Mythumb" and execcute the "myscript.bat' batch file. This idea is from Tim Medlin.

Windows only.

## [5] - Top [Linux]

This payload opens a terminal and executes "top."

Linux only.

## [6] - Terminal [MacOS]

This payload opens a terminal window on a Macintosh. See Samy's code for more information and how to make it more useful.

## [7] - Powershell [Windows]

This payload opens a powershell window and downloads the powershell file *http://YOUR_SERVER.com/Invoke-Shellcode.ps1* - it then launches it and executes it as a reverse http proxy.

Windows only.

## [8] - Sleep & Top [Linux]

This is a variation of payload #5. However, it waits until the user is inactive.
It does this by toggling the capslock key. It then waits to see if the user corrects this (turns off the capslock key). It waits for 10 minutes of inactivity (this can be adjusted by changing the max_wait variable.)

Once it decides the user is inactive, it executes the next instruction, which in this case is payload #5. It also jiggles the mouse to prevent the screen from locking. The function is used like this

`if (sleep_and_launch()) {payload;}`

It also only executes the payload once.
 
The sleep_and_launch routine i written to be OS independent.

## [9] - Sleep and Notebook [Windows]

This payload is similar to #8 except instead of executing payload #5, it executes a Windows payload #3.

Hopefully the sleep_and_launch routine will be useful to others.

## [15] - Print list

This prints the list of payloads in a short form because we forget things.

Those who have an evil bent may modify the code to find some more exploits, such as a way to get LSA secrets (from the Kautilya project), or download a file onto the computer and execute it (from the teensy project).


Enjoy!