Configure Input Director
Input Director lets us control multiple computers with the same mouse/keyboard combination.
If you can already use the common mouse/keyboard, skip this step
Download input director here https://www.inputdirector.com/downloads.html
Install, and run
On the client computers, click "security", then "Allow only these computer to take control"
Add the hostname (for example "W10DT714033") of all the director computers.
The director computers are the computers with the USB keyboard plugged into it.
On the director computers, click "client systems", then "add", and enter the hostname of each client computer
Each director computer should be the client to the other director computers
organize the monitor layout on the director computers
If input director is giving notifications about clients being available, click the three dots in the upper right, and turn off all notifications from input director

Setting up Remote Desktop
446 computers previously used a remote desktop half window to split a monitor. If you need to set this up, follow instructions here. Modern systems should use a hardware multiviewer instead.

Map Scratch folder
Open File Explorer
Right click on the computer hostname
click on "map network drive"
drive: Z:
Folder: \\allen\aind\scratch

Configure the windows power saving settings
Settings/System/Power
Sleep: Never
Screen off: Never
Advanced Power Settings:
USB Selective Suspend Disabled
PCI Express Link State Power Management Off
Long term, we should configure wake-on-lan, such that we can let the computer go to sleep and wake it up remotely, and schedule wake up times


Fiber Photometry
Not for every rig, for now 447-1(Green)-D, 447-2(Blue)-D, and 447-3(Red)-D; not tested by Alex
Install FIP_DAQ_Control repository
Git clone the repo.

 Arduino IDE (1.8x) Access the webpage and navigate to "Legacy IDE (1.8.X)", and download the installer for Win. Execute downloaded installer and follow the self-explanatory instructions. No need to change the save folder location from default (C/Program Files).

 TeensyDuino (Add-on for ArduinoIDE) Once Arduino IDE is installed, go to the Teensy webpage and download Windows XP / 7 / 8 / 10 / 11 Installer under Arduino 1.8.x Software Development category. Execute downloaded installer and follow the self-explanatory instructions. The installer will automatically find the location where ArduinoIDE was installed (C/Program Files).

 Once both are installed, open the ArduinoIDE software, go to Tools>Board and select Teensy4.1

 go to Tools>Port and select the COMport(Teensy Ports) corresponding to the Teenst4.1. This COMport# should be added to the ForagingSettings file.

 close the ArduinoIDE software, which will not be use for daily operation.
