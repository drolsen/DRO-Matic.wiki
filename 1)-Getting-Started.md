##<img src="http://www.freeiconspng.com/uploads/warning-icon-5.png" width="24"> Important
**Before we can even get started using the DROMatic OS, it is VERY important to know that this started out as a DIY project, so the actual dosing hardware this OS controls is not commercially available. You too will need to build the doser your own before this OS even beings to make sense. If you are looking for information and examples of the actual doser hardware requirements and construction you can do so by going to our <a href="https://github.com/devinrayolsen/DROmatic/wiki/5)-Hardware-Requirements">dosing hardware wiki page found here</a>.**

##<img src="https://cdn3.iconfinder.com/data/icons/party-flat-colorful/614/2575_-_Party_I-512.png" width="32"><img src="https://encrypted-tbn3.gstatic.com/images?q=tbn:ANd9GcRj5FD7n2dW-gIFsJOxrDS5DCbjt2N4p-sCdVmdKR-1VxOuo6TS" width="32"> Congratulations <img src="http://www.freeiconspng.com/uploads/celebration-icon-png-12.png" width="32"><img src="https://cdn0.iconfinder.com/data/icons/party-icons/110/Party-Poppers-512.png" width="32">
If you have in fact already have finished building your dosing hardware, then I say well done! You have made it very far, so now let me help you finish the project by presenting the DROMatic OS! 

###Format SD
First, lets format our MicroSD card using any OS of choice and then plug the SD card into your Arduino SD card adapter. Now you are ready to download a copy of the DROMatic OS from here on github. 

###Compile OS
Once downloaded, open up the DROMatic.ino file with either your own IDE (visual studio for example) or Arduino IDE. Compile/Upload the DROMatic.ino to your Arduino Mega 2560 and you should be ready to go.

###Create Crop
The very first screen the DROMatic OS will present you with on a freshly formatted SD card will be to create your first crop. 

Simply use the LCD keypad's up, down, left and right buttons to scroll through alpha/numerical characters and name your crop. Once you have your crops desired name, scroll to the done on screen and press select to start building your first crop. Building a crop can take up to about 20 - 30 seconds so please let finish before cutting power to Arduino.

Once your first crop has been built you should be present with your corp's home screen where you are given a HUD of the current time/date, EC/PPM, and PH levels of your target water.

![](https://github.com/devinrayolsen/DROmatic/blob/master/images/home-screen.jpg?raw=true)