The Teensy audio adapter has a line an mic input. Only one can be used at a time.    
  
The line input is stereo and can be attached to a jack to accept most audio signals. This includes guitars but you might have to amplify the signal with a booster pedal or a simple mixer before sending it into the Teensy. Going over the 3.3 limit of the device will result in clipping but you won't damage the device UNLESS you send in a modular level signal.  
  
Modular audio is -5V to 5V which is above the safe level to send into it. You'll need to attenuate and buffer the signal first with a circuit like [this](https://lushprojects.com/circuitjs/circuitjs.html?ctz=CQAgjCAMB0l3BWEBmATNA7AhAOBjVIAWfbEfc8yAKAHcQA2I8I5gTgZeZoA8QBaVG3ANkKDCM7MwqEADEATgHsAtgB0AzgBMApgDcAlgGMd1MBnacwrLiEI5w4eJCixISAEo6NBjQBcAQwA7E2oAcxAOO0gHKNQiFxp6fiIHcyk0jE4aCNTwLJA8+yhqPhxZGWEZCDA0QvAKyABrTQAHJT9qAOi0hhdkZCs+kAdkaDEXMGc4FHG4VFIEDBwGBjA2KIRoHHcV1FR1lcHiJ2c6HttiqKSLqIHOa-P7yM5nsGGaIwv02x-Et3g+3A0AYhAsCCmhASWFWT0GIhcCUmH1KdiczAQYimEmksgAwgFWgEjAY-EoFKj1hA1igYoxmLiQAB5IkqVqaAA2BiaOk0AFk8QAFPqQVCoojrBGFDBY0T1GQgAAqSk0ip0OiCGgAnpS2BACgMxBhhIz2rQdAodFpNAAzZTqDRqjXazRjZAANWoHhQFRsKTSNn60RcSESrgQ1ASYkGDh2hSi61kk1QAH0mCnICmEhsUwgMwDIGwsghQXnM6mZCnkNQFN8CsVUBgk6c4DWLo3fcwO1AWzRaw2m3ZB93JmcItYu4OJ7TuF6h7Ju4uEj3Ef1xivw5TlnYNuQELJkKL5bJFQALXyaIyWgJ+byaAKaII6WiaFQGLRaDm8jR6JQcwJhN+NrkpopKaGSmhKBoJIchyN7fgEygAK5BNaPiareARoUoNqaDcdTTkwtg0EAA).   
To deal with simple gates and triggers [these circuits](http://lushprojects.com/circuitjs/circuitjs.html?ctz=CQAgjCAMB0l3BWcMBsBmALAJhQdgWgJwAcYKCFIGaIWICkAUGLnQLQYbEgfcdc9ikKCFwgaNYVOhIAwgHsANooCmAYwAu8gE4gAako0BDAOYrGJnp25gw7a+CzcmGq4RRU+DgcIgwCaGBoCDhoeAiEGGAYUDK4KFiEkBgEWE5CaDZwjADuVgJsZDxoWMKFHliMuvx8RTVWzsjwjABKPBF0BeQePrRUvlIi-rn53CWjPEVMefUoMfW2dEzVGO6e7YSdjWDw2QAePCjEMXaHkHRgSCcxAKJ7GiraAHZGigA6AM4mRg+MB2yZJAAjwA5LFGjXEAAFRUKieHwAnp8AJZPT4AB1Rf2KxCQKEIPESSFYVHAMRhcMRn3kAFcNBisTM0GDFoSSazKm1QSdTgCwuBTsJOr5oORwKKkNIECNCvFHLU5SwPC5CVgeewlQKluBYhRCJtohhcEQELh4jFUJBNvECCEwJFIJcmhZJoq5bKPPallVXR41h6hk1slzNWVNbxAxhfNqpTLNf7xmtKtUsOzeWl1SIds1-riQCgIFF8zFIQBZeQAExpiiM2k+qgAbip3h9aRp0XTGEA) can be used. Note that the signals will be flipped but this can easily be dealt with in code.  
   
The mic input is mono accepts all types of standard elements as it already supplies any power them might need. Piezo, dynamic, electret microphone, or even a small speaker work fine.   
   
The line and microphone inputs are AC coupled, meaning a constant level will not be transmitted. This means you can't send CV into it like you could into an analogRead pin.      
    
There's also a line output on the top header. This will put out the same audio as what you've been hearing on your headphones. You can control the volumes of the line and headphone out separately.  
  
[Here's the pdf](https://github.com/BleepLabs/Dadageek-August20/blob/master/Class_5/Class%205%20breadboard%20setup.pdf) for the breadboard setup.    
  
![](https://raw.githubusercontent.com/BleepLabs/Dadageek-August20/master/images/Audio-input-anotated.png)    
    
 



