# Photocells   
Changes resistance based on how much light is hitting it. More light, lower resistance.   
To use it with the Teensy, hook one side of the photocell to the positive power row and the other to the analogRead pin. Also attached to the analog read  pin is one side of a 10k or 20k resistor. The other side of the resistor goes to ground.   
  
![](https://github.com/BleepLabs/Dadageek-August20/blob/master/images/photocell.jpg?raw=true)  
    
  
# Touch sensors
The teensy has touch sensors on some pins. 
In the code just use touchRead(pin) like you would for an analog read but you'll need to smooth out the readings. Check out my example [here](https://github.com/BleepLabs/Dadageek-August20/blob/master/Class_4/Class_4_-_smooth_expo_and_follow_examples/Class_4_-_smooth_expo_and_follow_examples.ino).   
You'll also need to make the surface area of the pin larger. You can use a small piece of wire looped around as seen here. I've just taped it to a piece of plastic. Special [conductive tape](https://www.adafruit.com/?q=conductive%20tape) or just [aluminum duct tape](https://www.lowes.com/pd/3M-1-88-in-W-x-150-ft-L-HVAC-Tape/4009603) attached to a wire then the pin work very well. So does fruit!
  
![](https://github.com/BleepLabs/Dadageek-August20/blob/master/images/touch-wire.png?raw=true)  
  
  
# Other sensors   
[Adafruit](https://www.adafruit.com/) and [Sparkfun](https://www.sparkfun.com/) have great categories for all types.  
Mouser has everything but is not easy to use if you don't know what you're looking for. 

An analog sensor is read in the same way as the photocell above. 
Things like a [force sensitive resistors](https://www.adafruit.com/product/166) and [soft pots](https://www.adafruit.com/product/178) can be hooked up in just the same way 

Digital sensors like an [accelerometer](https://www.adafruit.com/product/1120) or [color sensor](https://www.adafruit.com/product/1334) use SPI or i2c communications. These are simple to hookup using the appropriate libraries. Let me know which one you’re interested in and I’ll explain the example code.  
  
  
