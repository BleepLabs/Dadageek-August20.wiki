There are a tons of different types of LEDs you can used with Arduino devices but their communication protocols don't work well on the Teensies and can interfere with the audio library.  
This why the creator of Teensy made a [special library](https://github.com/PaulStoffregen/WS2812Serial) that works with WS2812 type lights.  
  
Any kind of lights marked [Neopixel](https://www.adafruit.com/?q=ws2812&sort=BestMatch), WS2811, WS2812, WS2812b, or SK6812 will work with this library. These LEDss have a single data line.   
LEDs like APA102 that have a separate clock and data line won't work. If you need to use another type of light consider using a cheap Arduino UNO or the Teeny LC to control the lights and have your main Teensy communicate with it using MIDI or [UART](https://www.pjrc.com/teensy/td_uart.html)
  
Another issue that can come up it the voltage level difference. The LEDs are supposed to run at 5V. They work ok at 3.3V but if you have a lot of lights or have wire longer than a meter or so going to your first light they won't work correctly. It can easily solved by using a [buffer chip](https://www.mouser.com/ProductDetail/Texas-Instruments/CD74HC4050E?qs=sGAEpiMZZMv4BkFy%252BbL2aBK9FLg9rzFyrpByreLXeHQ%3D). Power the chip with 5V (pin 1) and ground it (pin 8), connect your LED output pin to pin 3 and then the led signal input to pin 2.   
  
Each LED consumes almost 20mA of current when fully bright. USB can only supply 500mA or so and the 3.3V regulator only 200mA. If you use more than 10 LEDs at high brightness you'll need another [power supply](https://www.adafruit.com/product/1466). I've used 64 LEDs powered by the 5V on a Teesny just fine at medium brightness, though.   
  
["Neon" lights from adafruit](https://www.adafruit.com/product/3869)  
[![](https://raw.githubusercontent.com/BleepLabs/Dadageek-August20/master/images/neopixel_neon.jpg)](https://www.adafruit.com/product/3869)   
  