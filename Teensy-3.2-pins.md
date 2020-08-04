### Different pins on the Teensy can do different things.  
An analog pin can read analog voltages while a digital pin can only read on (3.3V) and off (0V aka ground).  
PWM pins can be used to vary the intensity of LEDs while a digital pin can only write on and off.   
Touch sensing pins can read how hard you re pressing on a piece of wire or other touch contact attached to them.      
More pins can be added using multiplexers which we'll talk about later in the course.  
  
![pins](https://github.com/BleepLabs/Dadageek-August20/blob/master/images/teensy-pinout-with-exclusions.png?raw=true)   
Teal pins are used by the audio bard so can't be used for anything else when it's in use. You can use pins 19 and 18 for other i2c devices, though.
Pink pins are used by the SD card reader on the audio adapter. They can be used for other SPI devices.   
More on what all this means later on in the class.  
