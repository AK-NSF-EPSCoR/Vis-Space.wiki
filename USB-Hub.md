# Raspberry Pi USB Hub Server


#### The Raspberry Pi Touchscreen Device on the DTN podium functions as a USB server. Any USB device plugged into any of its 3 USB ports not marked for Pi use should be automatically relayed to Hydra which is the client, and pop up on one of the main screens within 5-10 seconds.

The bottom right USB port is marked as reserved for the Raspberry Pi itself. This is to use a USB device (such as wireless mouse and keyboard) directly with the Pi, and not relayed to Hydra. Please use this port when mounting USB devices onto the Raspberry Pi.


***

## What to do if the USB hub isn't working:

#### 1. Checking the Windows Client

* First, make sure the VirtualHere client is running on Hydra by checking the icons in the bottom right corner of the Windows taskbar. 

    ![VIrtualHereWin](https://github.com/AK-NSF-EPSCoR/decision-theater-north/raw/master/Files_for_Wiki/VH.png)

* The client should run automatically on startup, but if it is not running for some reason, please launch it by either searching for it in the Start menu or launching it from the Frequently Used Applications folder. 
* Do not reboot the computer (Hydra), especially if you do not have log-in access. 
* If the client is running, double-click the VirtualHere icon in the Taskbar to open the client window and check that it is connected to the Raspberry Pi server called "Raspberry Hub"

    ![RaspberryHub](https://github.com/AK-NSF-EPSCoR/decision-theater-north/raw/master/Files_for_Wiki/Capture.PNG)

***

#### 2. Checking the Raspberry Pi Server

* Second, if the VirtualHere client is running on Hydra, but not connecting to the "Raspberry Hub" you will need to make sure the server is running on the Raspberry Pi Hub. 
* Touch the little 7" touchscreen on the podium to activate the Raspberry Pi interface (If it doesn't turn on, make sure it's powered with a microUSB cord connected to the top of the device). 
* The simplest way to make sure the server is running is to simply double click (with your finger) the "RunUSBHub.sh" script icon on the desktop
    * The touchscreen can be a little finicky when running and opening files, so make sure to keep clicking it until a new window pops up
    * When the window prompt pops up, simply press "Execute"
    * The server should now be running

##### If you actually want to check the server process is running, follow the steps below:
* First, there is a USB keyboard inside the podium, with the USB receiver in the keyboard battery compartment. Connect this keyboard to the bottom right USB port on the Pi, marked as reserved.
* Press <kbd>Ctrl</kbd> + <kbd>Alt</kbd> + <kbd>T</kbd> to launch the Terminal window
* Type in `ps -ef | grep vh` and press <kbd>Enter</kbd>
* If the USB server is running, you should receive the following output that the process `vhusbdarmpi3` is running
    ![Pi_process_output](https://github.com/AK-NSF-EPSCoR/decision-theater-north/raw/master/Files_for_Wiki/Pi_Output.png)
* If the server is not running, you have two options:
    * You can either reboot the Raspberry Pi so the server auto-starts, and after reboot, repeat the above process to make sure it's running
    * Or, type `sudo /usr/bin/vhusbdarmpi3` into a terminal window to launch the server manually

***
    
#### 3. Checking the Client can Communicate with the Server

* If you executed all of the above steps, made sure both the Windows Client and the Pi Server are running, but the Client still cannot see the "Raspberry Hub", go through the following steps:
    * On Hydra, open the VirtualHere Client from the Windows Taskbar > right-click "USB Hubs" > click "Specify Hubs..."

    ![Specify Hubs](https://github.com/AK-NSF-EPSCoR/decision-theater-north/raw/master/Files_for_Wiki/SpecifyHubs.png)

    * In the window that pops up, check the "Hubs" tab and make sure the IP address of the Hub `10.25.101.201:7575` is listed. If it isn't, add it with the "Add" button

    ![Listed Hub](https://github.com/AK-NSF-EPSCoR/decision-theater-north/raw/master/Files_for_Wiki/hubs.PNG)

    * Lastly, in the same window in the "Advanced" tab, make sure the "Enable Reverse Connections" box is checked

    ![AdvancedHubs](https://github.com/AK-NSF-EPSCoR/decision-theater-north/raw/master/Files_for_Wiki/AdvancedHubs.PNG)

*** 

## If none of the above works:

* Consult DTN support such as Tom or Dayne
* If support is not available or cannot solve the issue, make use of the following VirtualHere resources:
    * [Official VirtualHere Website](https://www.virtualhere.com/home)
    * [VirtualHere Linux FAQ](https://www.virtualhere.com/oem_faq)
    * [VirtualHere Linux USB Server](https://www.virtualhere.com/usb_server_software)
    * [VirtualHere USB Client](https://www.virtualhere.com/usb_client_software)
* If you were unable to resolve the issues through any of the above, raise it at the official VirtualHere Support Forum
    * [VirtualHere Support Forum](https://www.virtualhere.com/forum/1)
