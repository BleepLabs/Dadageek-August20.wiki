The Teensy audio adapter has a line an mic input. Only one can be used at a time.    
  
The line input is stereo and can be attached to a jack to accept most audio signals. This includes guitars but you might have to amplify the signal with a booster pedal or a simple mixer before sending it into the Teensy. Going over the 3.3 limit of the device will result in clipping but you won't damage the device UNLESS you send in a modular level signal.  
  
Modular audio is -5V to 5V which is above the safe level to send into it. You'll need to attenuate and buffer the signal first with a circuit like [this](https://lushprojects.com/circuitjs/circuitjs.html?ctz=CQAgjCAMB0l3BWEBmATNA7AhAOBjVIAWfbEfc8ycgUwFowwAoAdxADYjwxUQBOdt16QmADxB1UfcMgjIMMrlx4gAYgCcA9gFsAOgGcAJjQBuASwDGNJgHN+g1EWoCQqDMKhiQOXnwU8IMDgQZV4ggGsDAAdNABcmAENXSBxwdmpkZEEwdO8UaGQocHh4cGgnSD4qyAQs4jB5JDByyCCGyHZkBD4idgws4pLWZNSwIi5CVJcRNkn7FAHp4czBFxW06hELEfAMbPHdwU3YEtQw6D6nTt7UZCrOSAUYOGY2dZzqCo3PcTA+CHYchSHCU4F4AHkogltFEDAAbMzhGgGACyAGEAArpSCoLxEP7fIj9NKFUIgAAqmgM5JoNAAdvoAJ5eP4QPYLQoYaRkmIsGjqGiGAwAMy0en0NPpTIMyAKADUmAAlNJCCScVUZZLUJCbKDQBBMJyFLKpHCfFx-Dx8AD6nGtkGtTiq1oQ9pOcD87AQ7FQrodqGtNuQTHUOzA7Lmbg8QXgIZ2UfABwT1BjcDjkfcrkzycGabsYwmmYLKGIRREyoTlezTjLIQyBVrMANvwwqSk0mwvGQOJCYIpAAszPoDBYBQlYjRh-oEgY6TQWAZtGZDIY4cj9CZNHDYgkbOvhZp1AYzLEDLEqfpNPoLGY4XDx+uEloAK50oX6MwMicJd+aYUGGYUDCFR1UYYRhhyVU0A1Q1IEKOhoOcQR1WoM5bSIe1HUqHAXTdF5vV9TCAzQ4NQwtFQLXZFMhjI7J2RcRxdSJNM2Eo-ZlCopggA) can be used. Note that the signals will be flipped but this can easily be dealt with in code.  
   
The mic input is mono accepts all types of standard elements as it already supplies any power them might need. Piezo, dynamic, electret microphone, or even a small speaker work fine.   
   
The line and microphone inputs are AC coupled, meaning a constant level will not be transmitted. This means you can't send CV into it like you could into an analogRead pin.      
    
There's also a line output on the top header. This will put out the same audio as what you've been hearing on your headphones. You can control the volumes of the line and headphone out separately.  
  
[Here's](https://github.com/BleepLabs/Arduino-Light-And-Sound/wiki/Audio-adapter-board) more info about the audio adapter board.  
  
![](https://raw.githubusercontent.com/BleepLabs/Dadageek-August20/master/images/Audio-input-anotated.png)    
    
 



