The Teensy audio adapter has a line an mic input. Only one can be used at a time. 
The line input is stereo and can be attached to a jack to accept most audio signals.  This includes guitars but you might have to amplify the signal with a booster pedal or a simple mixer before sending it into the Teensy. Going over the 3.3 limit of the device will result in clipping but you won't damage the device UNLESS you send in a modular level signal.
Modular audio is -5V to 5V which is above the safe level to send into it. You'll need to attenuate the signal first with a circuit like this.  
The line and microphone inputs are AC coupled, meaning a constant level will not be transmitted. This means you can't send CV into it like you could into an analogRead pin.   

The mic input is mono accepts all types of standard elements as it already supplies any power them might need. Piezo, dynamic, ecrete, or even a small speaker work fine.  
  
![](https://raw.githubusercontent.com/BleepLabs/Dadageek-August20/master/images/Audio-input-anotated.png)  
  
[Here's the pdf](https://github.com/BleepLabs/Dadageek-August20/blob/master/Class_5/Class%205%20breadboard%20setup.pdf) for the breadboard setup. 



