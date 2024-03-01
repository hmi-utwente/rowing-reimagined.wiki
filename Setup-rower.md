# 1. Physical setup
For the physical setup of the rower, the rowing machine, tundra tracker dongle and VR headset need to be connected to the participant's computer. Additionally, the trackers need to be placed on the RP3 machine as discussed in the [first time setup](https://github.com/hmi-utwente/rowing-reimagined/wiki/First-time-setup). 


# 2. Participant computer setup
On the participant's computer, three programs need to be started. The RP3 Interface, the data WebSocket and Resonite.

## 1. RP3 interface
![RP3 Interface](https://github.com/hmi-utwente/rowing-reimagined/assets/33281082/365439ee-d09e-446d-aa99-68baedd96f78)

Boot up the RP3 interface using the .exe application. Click the find machine button. A list of COM names should appear in the menu on the left hand side. These are all the detected USB devices. Select the one the RP3 machine's usb is connected to. Usually this is the one with the highest number. If you've selected the right port, the graph will spike up. If you've not selected the right port, close the program and start it up again. Then choose a different port.
Once you have the right port you can leave this program running in the background.

## 2. Data WebSocket
![Pasted image 20231031134118](https://github.com/hmi-utwente/rowing-reimagined/assets/33281082/344655a0-c8b9-4f3c-bf4f-a00916d74bfd)

Boot up the data WebSocket using the .exe application. In this program first click open file to navigate to the location where you want to save your file and give it a name. Afterwards press the start button at the bottom of the application to start collecting data. Preferably do this just before a training/race is started. Once you have collected the data press stop to stop collecting data. 
To collect new data, select a new file. Then press start again.

## 3. Resonite join world
Boot up Resonite, within the menu navigate to the contacts tab. Here, join on the account that has started up the Resonite platform world. As described in the [Resonite basics](https://github.com/hmi-utwente/rowing-reimagined/wiki/Resonite-basics#inviting-other-accounts)

# 3. In world setup
When joining the world follow these steps to set up for rowing.

## 1. Equipping an avatar
Equip the avatar at the pedestals using the equip avatar button. Don't equip the avatar by the pop up menu when clicking the avatar. This will disable the equip button.

## 2. Calibrating trackers
To calibrate the trackers from the real world to the virtual world sit physically on the RP3 machine. Then in the virtual world, enter the seat on the virtual RP3 machine. You can do so by clicking on any of the translucent parts and clicking enter seat on the pop up. You can jump using the controller at any point to get off.

When on the RP3 machine select all the trackers by clicking the select tracker button for each tracker. Then pointing and clicking on the appropriate tracker that you see floating around in the virtual world. This [video](https://youtu.be/I-3PoaTXmtY) shows an example of the selection in VR.

After having selected all trackers, click align and save. Then go to the Adjust alignment tab. Here make any changes to rotation or position of individual objects. You can do this until you feel that the physical and virtual RP3 machine line up. Then, jump using the controller to get out of the seat. This [video](https://youtu.be/kD5ErgqI3l8) shows an example of adjusting the alignment

## 3. Entering the boat
To enter the boat at the dock, there is a simple menu for each seat that isn't occupied by an avatar. Click all buttons from top to bottom to enter the seat. If you do not yet want to enter the seat, but just want to load the configuration, you can forego clicking the 4th button for now.