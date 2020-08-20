The [audio adapter board](https://www.pjrc.com/store/teensy3_audio.html) has the ability to input and output stereo audio at a 44.1kHz sample rate and 16 bits of resolution, aka “CD quality’ sound. The board contains an audio codec chip that is able to input and output analog signals much faster than the Teensy could on its own. Even devices as fast as phones rely on other specialized chips like this to specific tasks much more quickly than the main processor could do on its own.  
  
### Installing  
To install the audio adapter, first remove the USB cable from the Teensy.  
Make sure the audio board is installed with the 1/8' jack on the same side as the USB jack and that all the pins are lined up. If it is hanging over one side or if it’s backwards you can damage the chips on the audio board.  

![](https://raw.githubusercontent.com/BleepLabs/Dadageek-August20/master/images/audio-adapter-installation.png)

You can remove the adapter board while the Teensy is on. It won’t hurt anything but you’ll need to reset the Teensy to get audio working again. 
The LED in the top right corner of the Teensy will light up and flicker a bit when the audio adapter is in use. 

Some of the Teeny's pins are used to communicate with the adapter board so we can’t use them to do other things. (There are some caveats to that when using SPI or I2C but we'll talk about that later.)  
  
![](https://raw.githubusercontent.com/BleepLabs/Dadageek-August20/master/images/audio-adapter-pins.png)  
  
We won’t need the audio output jack we’ve been using on the board today but soon we’ll use it as an audio input. For now we can leave it there and hook up the volume pot like the other pots.  
   
[Class 3 breadboard layout PDF](https://github.com/BleepLabs/Dadageek-August20/blob/master/Class_3/Class%203%20breadboard%20setup.pdf)  
  
![](https://raw.githubusercontent.com/BleepLabs/Dadageek-August20/master/images/Class-3-breadboard-setup.png)  
    
  
### Design Tool   
To use the audio board we’ll need the Teensy audio library, which was installed with teensyduino, and the associated [design tool website](https://www.pjrc.com/teensy/gui/).  
  
Two things are always needed when making a new design for the adapter board. 
The sgtl5000 control object, located near the bottom in the menu on the left. This is the type of codec chip on this specific adapter board.  
The i2s output located in the output section. i2s is the digital communication protocol the chip uses.   
  
The first step in adding these objects to our code is to just drag them from the left menu to anywhere in the middle.    
We’ll need something to make sound so for this example we’ll use two "waveform" oscillators from the synth section and mixer from the mixer section.  
  
  ![](https://raw.githubusercontent.com/BleepLabs/Dadageek-August20/master/images/audio-tool-overview.png)
  
Next we’ll need to connect these objects.   
Inputs are on the left, outputs on the right.   
A single output can go to multiple inputs but to get multiple outputs to go to a single input you need a mixer.   
Click on the dots on the right or left of an object to draw a patch cable.   
The sgtl5000 control object just hangs out and isn’t connected to anything.   
  
  ![](https://raw.githubusercontent.com/BleepLabs/Dadageek-August20/master/images/audio-tool-connections.png)
  
Here we have two oscillators that get mixed together then go to both of the outputs of the adapter board.   
  
Now to export the block of code we’ll need. It is just to set up the devices and their connections. We’ll need to tell them what to do.   
Press the red export button at the top and copy the pre selected text. It will look like this:  
  
`#include <Audio.h>`  
`#include <Wire.h>`  
`#include <SPI.h>`  
`#include <SD.h>`  
`#include <SerialFlash.h>`  
  
`// GUItool: begin automatically generated code`  
`AudioSynthWavetable      wavetable1;     //xy=190,227`  
`AudioSynthWavetable      wavetable2; //xy=201,278`  
`AudioMixer4              mixer1;         //xy=383,245`  
`AudioOutputI2S           i2s1;           //xy=591,244`  
`AudioConnection          patchCord1(wavetable1, 0, mixer1, 0);`  
`AudioConnection          patchCord2(wavetable2, 0, mixer1, 1);`  
`AudioConnection          patchCord3(mixer1, 0, i2s1, 0);`  
`AudioConnection          patchCord4(mixer1, 0, i2s1, 1);`  
`AudioControlSGTL5000     sgtl5000_1;     //xy=484,355`  
`// GUItool: end automatically generated code`  
  
  
### Code  
For the next step refer to [Class 3 - audio_library_base.ino](https://github.com/BleepLabs/Dadageek-August20/blob/master/Class_3/Class_3_-_Audio_library_base/Class_3_-_Audio_library_base.ino)


