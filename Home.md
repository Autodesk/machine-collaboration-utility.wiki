The Escher system requires that each gantry has a dedicated IP address and computer to facilitate communication. To satisfy this requirement, the system uses one raspberry pi computer per gantry and an additional raspberry pi computer as a master controller for all the gantries.

Below are instructions for installing HardwareHub software on each Raspberry Pi. The process for setting up each raspberry pi is nearly identical. The furthest left gantry (closest to X origin) will be labeled botA and each sequential gantry will be named with a sequential letter of the alphabet, (i.e. botB, botC, etc…)

We will start by setting up "botA". Repeat these steps for botB, botC, ... etc... as necessary.

### Prerequisites:
* HardwareHub currently only supports Marlin firmware and similar Serial based CNC firmware. In the case of incompatible firmware, please contact us to sort out details.
* We are assuming that you will be setting up each Raspberry Pi from a Windows machine. 
* Your computer and each Raspberry Pi needs to have access to the same network. Be sure that your ethernet or wifi router has enough available ethernet ports to support the number of gantries you are connecting. In case more ports are needed, an ethernet switch can extend the number of available ports.
* You will need to have Bonjour installed in order to access each Raspberry Pi at a "Human-Friendly" IP address. Download Bonjour Print Services for Windows here. After installing Bonjour, and also in the case of networking issues, restarting the computer is a good first-step remedy.
* The HardwareHub user interface is browser-based, however, it has only been tested with Chrome. If you do not currently have Chrome installed, here is a download link.

### Shopping list

In order to set up one HardwareHub, you will need the following:

* 1 Raspberry Pi 3 (Note, the software should work on any version of Raspberry Pi but has only been tested on Raspberry Pi V3)  
<img alt="Raspberry Pi" src="https://raw.githubusercontent.com/Autodesk/machine-collaboration-utility/master/Asset-Storage/Wiki/Installing-MCU/raspberry-pi.jpg" width="600">
* 1 Raspberry Pi power supply  
<img alt="Raspberry Pi Power Supply" src="https://github.com/Autodesk/machine-collaboration-utility/blob/master/Asset-Storage/Wiki/Installing-MCU/power-supply.jpg?raw=true" width="600">
* 1 micro SD card, 4 gigabytes or larger and a micro SD card adapter.  
<img alt="Micro SD Card" src="https://github.com/Autodesk/machine-collaboration-utility/blob/master/Asset-Storage/Wiki/Installing-MCU/sd-card.jpeg?raw=true" width="600">  
* 1 ethernet cable  
<img alt="Ethernet Cable" src="https://github.com/Autodesk/machine-collaboration-utility/blob/master/Asset-Storage/Wiki/Installing-MCU/ethernet-cable.jpg?raw=true" width="600">

* Access to a router with available ethernet ports (or connect via wifi (not covered in this wiki))  
<img alt="Router" src="https://github.com/Autodesk/machine-collaboration-utility/blob/master/Asset-Storage/Wiki/Installing-MCU/router.png?raw=true" width="600">

* A hardware device that you want to control and any associated components. (i.e. A 3D printer, 3D printer power supply, a USB cable to connect a printer's firmware board to the Raspberry Pi)

1. Download the latest "HardwareHub" Raspberry Pi image from the "HardwareHub Releases" page.
2. Unzip the downloaded file.
3. Install the unzipped "hardwarehub_vX.X.X.img" file onto a micro SD card.  
--* On Windows, you will use Win32DiskImager to write HardwareHub onto the SD card. Download this software here.  
--* Install the Win32DiskImager software. Be sure to create a desktop icon.  
--* When the software installation is complete, uncheck both "View Readme.txt" and "Launch Win32DiskImager".  
<img alt="Win32 Setup" src="https://github.com/Autodesk/machine-collaboration-utility/blob/master/Asset-Storage/Wiki/Installing-MCU/win32.jpeg?raw=true" width="600">

4. From your desktop, right-click on the "Win32DiskImager" icon and select "Run as administrator".  
<img alt="Run as admin" src="https://github.com/Autodesk/machine-collaboration-utility/blob/master/Asset-Storage/Wiki/Installing-MCU/admin.png?raw=true" width="600">

5. Open a File Explorer window.  
<img alt="Open file explorer" src="https://github.com/Autodesk/machine-collaboration-utility/blob/master/Asset-Storage/Wiki/Installing-MCU/file-explorer.jpeg?raw=true" width="600">  

6. Take note of the available File Drives and their corresponding letters.  
<img alt="Available drives before" src="https://github.com/Autodesk/machine-collaboration-utility/blob/master/Asset-Storage/Wiki/Installing-MCU/find-sd-before.jpeg?raw=true" width="600">  

7. Insert your SD card. You should see the File Explorer window create an additional icon and corresponding letter.  
<img alt="SD Card After" src="https://github.com/Autodesk/machine-collaboration-utility/blob/master/Asset-Storage/Wiki/Installing-MCU/find-sd-after.jpeg?raw=true" width="600">

8. In the Win32DiskImager software, select the letter that represents your SD Card. Make sure you have the correct drive for the SD card selected.  
<img alt="Select SD Card" src="https://github.com/Autodesk/machine-collaboration-utility/blob/master/Asset-Storage/Wiki/Installing-MCU/select-card.jpeg?raw=true" width="600">  

9. Click on the folder icon and select the unzipped "hardwarehub_vX.X.X.img" file.  
<img alt="Select SD Card" src="https://github.com/Autodesk/machine-collaboration-utility/blob/master/Asset-Storage/Wiki/Installing-MCU/select-image.jpeg?raw=true" width="600">  

10. In the Win32 Disk Imager software, click on the "Write" button to write the HardwareHub software onto your SD card.  
11. Select "Yes" to confirm. Note, this will delete any files currently stored on the SD card. Writing the SD card image should take 5-10 minutes. Go grab some coffee and talk to your dog about the weather.
12. When the process is complete, a dialog box will pop up saying "Write Successful". Click "Ok".  
13. Remove the SD card.  
14. (While powered down) insert the SD card into the Raspberry Pi.  
<img alt="Insert SD to Raspberry Pi" src="https://github.com/Autodesk/machine-collaboration-utility/blob/master/Asset-Storage/Wiki/Installing-MCU/insert-card.jpg?raw=true" width="600">  

15. (While powered down) connect one side of your ethernet cable to the Raspberry Pi and the other side to your ethernet router.  
<img alt="Plug Ethernet to Raspberry Pi" src="https://github.com/Autodesk/machine-collaboration-utility/blob/master/Asset-Storage/Wiki/Installing-MCU/set-up-ethernet.jpg?raw=true" width="600">  
<img alt="Plug Ethernet to Router" src="https://github.com/Autodesk/machine-collaboration-utility/blob/master/Asset-Storage/Wiki/Installing-MCU/set-up-ethernet-2.jpg?raw=true" width="600">  

16. Connect power to your Raspberry Pi.  
<img alt="Plug in the Raspberry Pi" src="https://github.com/Autodesk/machine-collaboration-utility/blob/master/Asset-Storage/Wiki/Installing-MCU/power-pi.jpg?raw=true" width="600">  

17. Wait 60 seconds for the Raspberry Pi to become available on the network.  

18. Download the application PuTTY [here](https://the.earth.li/~sgtatham/putty/latest/x86/putty-0.67-installer.msi). We will use this application to log into the Raspberry Pi.  
19. Install the PuTTY application.
20. Open the PuTTY application.
21. Enter "hardwarehub.local" into the "Host Name (or IP address)" field and then click "Open".
 
PuTTY will now open a terminal. If this is your first time connecting, your will be asked to approve a security certificate; go ahead and accept by hitting "enter". Once the terminal is up, it will prompt you for a user. Enter "pi" and then hit "enter".
PuTTY will ask for a password. The default password is "raspberry". Enter this into the terminal.
You'll notice that when you type, nothing happens. The terminal hides your typed password on purpose. Just keep typing the password. When you have finished typing "raspberry" hit "enter".
Set up your Raspberry Pi
Open the configuration dialog by typing "sudo raspi-config" and then hitting "enter".
Enjoy the retro blue screen. Warning, your mouse is no good here. You can navigate by using the arrow keys on your keyboard. You can select a highlighted option by hitting "enter" on your keyboard

Select "1 Expand Filesystem" and hit "enter".
After the SD card is done resizing, select "OK" by hitting "enter".
Navigate to "9 Advanced Options" and select it by hitting "enter".
Navigate to "A2 Hostname" and select it by hitting "enter".
Read the naming convention rules and then hit "enter"
Erase (with backspace) the existing name "hardwarehub" and replace it with a unique name, appropriate for the gantry that it will be connected to. i.e. "botA".
Be sure to keep track of the new name.
After you have entered the desired name, hit "enter".
Select "Finish". You have to use the "right" arrow in order to highlight it.
Select "Yes" when asked to reboot.
Don't worry. This will not restart your computer, this will only restart the Raspberry Pi.
When the Pi reboots, the PuTTY connection will be lost; go ahead and close the terminal window.
Your device should now be available at "http://yourgantryname.local", or per the name used in these instructions "http://botA.local". Open Chrome and enter the appropriate url.
Be sure to include "http://" or else the website may not load.
If everything is set up correctly, your web-browser should look like this:

Give the Raspberri Pi a minute or two to reboot; if your browser can't find the page at the url "http://your-bot-name.local", refresh until it shows up. If it takes longer than 5 minutes, there is a problem.
Your Raspberry Pi is now set up with HardwareHub!

For a system with 2 gantries, you would need to set up 3 Raspberry Pi's. The Raspberry Pi hostnames (as set in step 13.5) need to be named as follows:

botA
botB
conductor
For a system with 5 gantries, you would need to set up 6 Raspberry Pi's. The Raspberry Pi hostnames need to be set as follows:

botA
botB
botC
botD
botE
conductor
Other numbers of gantries work as well. These are just examples for 2 and 5 gantry systems.