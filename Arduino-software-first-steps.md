### Here’s how to get everything up and running so you can upload code to your Teensy:

![Image of Teensy on Breadboard](https://github.com/BleepLabs/Dadageek-August20/blob/master/images/teensy-on-breadboard-for-start-guide.png?raw=true) 

1. Download and install the[ Arduino IDE](https://www.arduino.cc/en/Main/Software) (not the web editor) and[ teensyduino](https://www.pjrc.com/teensy/td_download.html). 
Don’t use the win 10 app store version, just download the installer.  
For OSX use the "installer" if you can. If you get the "software" that's fine but we have had a few issues with it.
1. Install the Arduino IDE first, then Teensyduino.
1. Download this zip file of all the code we'll be using in the first class and unzip it somewhere convenient. 
1. Open up Arduino. Go to Files > examples > 01.basics > Blink
1. Plug your teensy up to your computer with the USB cable. The device has a tiny led in the top right corner that will make a tiny blink every second. Your computer might also install some things which is fine. 
1. In Arduino go to the tools menu. Under Board select “Teensy 3.2 / 3.1” 
Under port select whichever one says “Teensy 3.2” under “Teensy ports”. The port number on yours will be different and will change based on the USB port you're using. It will show also up differently on different systems.  
   * PC:\
![PC port selection](https://github.com/BleepLabs/Dadageek-August20/blob/master/images/pc-port-selection.png?raw=true)

   * OSX: \
![OSX port selection](https://github.com/BleepLabs/Dadageek-August20/blob/master/images/osx-port-selection.png?raw=true)

1. Open File>Examples>01.Basics>Blink 
This file might already be open but some systems start with a blank sketch. 
1. In the new widow that opened for "Blink" Go to sketch > Upload. The Arduino IDE will do some work then the Teensyduino window will pop up. It should automatically upload the code. If Arduino or the Teensyduino window says this didn’t happen, press the small white button on the Teensy.   
![Teensyduino window](https://github.com/BleepLabs/Dadageek-August20/blob/master/images/teensyduino%20window.jpg?raw=true)   
The Teensyduino window  
************
8. The LED on the teensy should be blinking much brighter now. Now lets get some of the code you downloaded onto the Teensy.  
In that zip you got from the [class folder](https://drive.google.com/open?id=1ZmY5dxboq-nV-116lR2aDetTndwpMOzo), open up “Class_1_-_0_-_short_blink.ino” and upload it just like before. The LED should be making short, dim blinks again.  

Now you’re ready to learn how to use all this to make your own weird music/noise/art/??? Device!  
