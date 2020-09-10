There are a tons of different types of LEDs you can used with Arduino devices but their communication protocols can interfere with the audio library.  
This why the creator of Teensy made a [special library](https://github.com/PaulStoffregen/WS2812Serial) that works with WS2811 type lights.  
  
Any kind of lights marked [Neopixel](https://www.adafruit.com/?q=ws2812&sort=BestMatch), WS2811, WS2812, WS2812b, or SK6812 will work with this library. These LEDss have a single data line.   
LEDs like APA102 that have a separate clock and data line won't work. If you need to use another type of light consider using a cheap Arduino UNO or the Teeny LC to control the lights and have your main Teensy communicate with it using MIDI or [UART](https://www.pjrc.com/teensy/td_uart.html)
  
["Neon" lights from adafruit](https://www.adafruit.com/product/3869)  
[![](https://raw.githubusercontent.com/BleepLabs/Dadageek-August20/master/images/neopixel_neon.jpg)](https://www.adafruit.com/product/3869)   
  