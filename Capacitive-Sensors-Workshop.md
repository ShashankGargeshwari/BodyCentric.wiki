# Capacitive Sensors \ Touch of Magic

Capacitive sensors are devices used to specifically detect touch inputs (although they can detect a host of other objects, including non-conductive ones). They basically measure the capacitance created between the sensor and the target (usually a finger or a hand). For the workshop, we used Adafruit's CAP1188 sensor that can detect up to 8 inputs simultaneously. We played around with the sensors initially to get to grips with them, then we tried to figure out how to use them in novel interactions. 

**NOTE:** Throughout this wiki page, key means inputs for the Capacitive Sensor and TouchPad means a touch sensitive button.

Our brief was to figure out two interactions, one at the finger level and one at the body level. I figured that I would make the following interactions  
* **9 TouchPad** - One interesting application of the multiple sensors I thought was to multiplex them to exponentially increase the sensor resolution. If multiplexed, a capacitive sensor with n inputs can theoretically be used to detect (2^n - 1) points. The 9 TouchPad sensor was a workbench to figure out if it was indeed possible and accurate.
* **Wave Controller** - The Microsoft Kinect with its Depth Camera and Computer Vision could figure out various human motions and use them as inputs for games, but can something like that be done much cheaper and in a DIY Fashion? The body level interaction aimed to use the capacitive sensors as inputs for hand waves to control a game.   


## 5 Key Atmel Sensor vs 8 Key Adafruit Sensor
I had the initial idea of multiplexing sensor inputs so that I can go beyond the 8 key limit of the Adafruit sensor, so I actually took the 5 Key Atmel Sensor home, since it should theoretically detect among (2^5 - 1) touchpoints. Big mistake. 
Turns out the 5 Key Atmel can detect only one input at a time, so the inputs couldn't be multiplexed. This pretty much capped the input limit to 5. Moreover, my next interaction, which was to detect hand wave inputs, would work better if it could smoothly detect waves. With no option to detect multiple inputs, the wave detection was **choppy**, rendering it pretty much useless. I decided to turn in the 5 Key Sensor to get the 8 Key one and try the same. 

## Implementation
### 9 TouchPad
<a href="url"><img src="https://drive.google.com/uc?id=1XFVar4S18PEE4Fw0io-S3F_fcJPr0mHF" align="middle" height="480" ></a>  

<br/><br/>
To test out the multiplexing method, I figured out I'd use 4 keys and have 9 TouchPads (because 3 keys afford 7 TouchPads which leads to a very weird shape and aspect ratio to arrange the pads in). I created the TouchPad board as shown above. 
  
  
  
<a href="url"><img src="https://drive.google.com/uc?id=1xnqaYZ5KM4P17Q8Q9v-h5sspy35PLFxB" align="middle" height="480" ></a>

Wires from the 4 keys of capacitive sensors are fed through the back of the board using branching wires like the ones above. The Highest bit needs only two wires since it is used in Pad 1 and 9. The Second needs 4 wires to be used in Pad 5,6,7,8. The Third needs 5 wires to be used in Pad 3,4,7,8,9. The Fourth needs 4 wires to be used in Pad 2,4,6,8. 

Later, I made an Arduino sketch such that the sketch interprets the activation pattern of the 4 keys as a Pad. Since clearing the Serial Monitor in the Arduino IDE is not an option, I used putty to read the Serial Output from the Arduino. 

The final result is as below  
  
[![Final Woking Prototype](https://img.youtube.com/vi/Xc9lzqdKPXw/0.jpg)](https://www.youtube.com/watch?v=Xc9lzqdKPXw)  
  
  



