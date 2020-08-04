### The [Arduino language reference](https://www.arduino.cc/reference/en) has documentation on all of the functions, variables, and structural elements of the language. 

### Functions 
One of the first functions we will be using is digitalWrite
`digitalWrite(pin, value); `   
We don't need to know all the work that goes in to actually making this happen in the chip. We just have to give the function the pin number that we want to change and what we want to change it to.  
  
'value = analogRead(pin);`
This function takes the pin number as an input an outputs the reading from that pin. Here it is stored in the variable "value"   
  
`current_time = millis();`
The millis function returns how many milliseconds have elapsed since the device was turned on. We don't have to give 

### Shortcut keys:  
Ctrl / Option + t  =  Format text with nice spaces and tabs  
Ctrl / Option + u  =  Compile and upload to teensy


### Bits and Bytes, Reads and Writes  
1 bit can represent 2 values, 0 and 1  
2 bits can describe twice as many values as 1 bit: 0,1,2,3  
Each time you add a bit you can describe twice as many values.   
2^2=4  
2^3=8  
2^4=16   
2^8=256  
2^32=4,294,967,296  
  
The standard analogWrite “bit depth” is 8 bits (256 values)  
The standard analogRead “bit depth” is 10 bits (1024 values)  
We can use the following lines in our code setup have both analogRead and Write be 12 bits(4096 values)  

`  analogReadResolution(12); // 0-4095 range`  
  `analogWriteResolution(12); // 0-4095 range`

While were in setup we should add this line to make our analogReads less noisy 
`  analogReadAveraging(64);`


### Variables
Use “unsigned long” or uint32_t for huge numbers like time. 0 - 4,294,967,296
Use “int” int16_t for most things where you need just whole numbers  -32,768 to 32,767
“Byte” can only hold values from is 0-255 because its just 8 bits 
“Float” is for decimal values and can represent numbers in the billions but is slower to use. 

1 = HIGH = true
0 = LOW = false

### Memory
The Teensy 3.2 has 256k Bytes of program space storage. This cannot be changed by the device. It’s where you upload the code to.
It has 64k Bytes of RAM. This is where we store variables. It all goes away when the device resets
An int is 2 Bytes, a float or unsigned long is 4. It can fill up very quickly with large arrays or delay banks. 
You can read and write to SD cards for storage but just like on a computer it’s slower than RAM or program space. 

