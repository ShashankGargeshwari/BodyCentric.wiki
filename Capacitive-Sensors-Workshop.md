# Capacitive Sensors \ Touch of Magic

Capacitive sensors are devices used to specifically detect touch inputs (although they can detect a host of other objects, including non-conductive ones). They basically measure the capacitance created between the sensor and the target (usually a finger or a hand). For the workshop, we used Adafruit's CAP1188 sensor that can detect up to 8 inputs simultaneously. We played around with the sensors initially to get to grips with them, then we tried to figure out how to use them in novel interactions. 

**NOTE:** Throughout this wiki page, key means inputs for the Capacitive Sensor and TouchPad means a touch-sensitive button.

Our brief was to figure out two interactions, one at the finger level and one at the body level. I figured that I would make the following interactions  
* **9 TouchPad** - One interesting application of the multiple sensors I thought was to multiplex them to exponentially increase the sensor resolution. If multiplexed, a capacitive sensor with n inputs can theoretically be used to detect (2^n - 1) points. The 9 TouchPad sensor was a workbench to figure out if it was indeed possible and accurate.
* **Knee Controller** - The Microsoft Kinect with its Depth Camera and Computer Vision could figure out various human motions and use them as inputs for games, but can something like that be done much cheaper and in a DIY Fashion? The body level interaction aimed to use the capacitive sensors as inputs for Knees to control a game.   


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
  
[![Final Working Prototype](https://img.youtube.com/vi/Xc9lzqdKPXw/0.jpg)](https://www.youtube.com/watch?v=Xc9lzqdKPXw)  
  
  
### Knee Sensing Game
To experiment with novel body-level interactions, I decided to work with action-at-a-distance. This would require large capacitive sensing pads, so I resorted to squares of aluminum foil of side ~17cm. These sensors were able to sense body parts from as far as 10cms perpendicular to the plane of aluminum foil. I initially thought of having them under the table to detect hand waves above the table, but the placement offered an intriguing opportunity to play a game with your knees instead. 

[![Setup for the Knee Sensing Game](https://img.youtube.com/vi/glkAKfya6SA/0.jpg)](https://www.youtube.com/watch?v=glkAKfya6SA)

Calibrating the sensor while sitting at the chair gives it a good baseline to detect knees. Once this is done, raising one's leg onto their toes would trigger the sensor, so I could then go on and think of what sort of game such interactions would afford. I was using four sensing pads, so I decided the split them halfway to be activated by the left and the right knee. the 2 sensing pads on either side allowed for 4 positions of each leg i.e. Not active, outermost position, innermost position and then midway.

As a vehicle for the interaction, I decided to repurpose an example used in Daniel Shiffman's book "Nature of Code". I tinkered with the code for their box2d collisions example and made a game where boxes are continuously spawned from the top and you have to raise your knees to create holes in the floor through which they can fall. An ideal version of this game would calculate how good you are at letting boxes through without having them touch the floor. Find the final result below 

[![Final Knee Sensing Game](https://img.youtube.com/vi/SCaca8cMqW4/0.jpg)](https://www.youtube.com/watch?v=SCaca8cMqW4)

## Summary
In conclusion, capacitive sensors offer an opportunity to interact with objects using one's body in a very natural way without having to result to external interaction mediators. Though the technology feels a little floaty at the moment, I would guess the non-hobbyist, professional sensors will be more precise and robust, and such interaction could change the way we interact with the technology around us for good. The capacitive touchscreen is a good indicator of how ubiquitous natural interactions can become if properly executed. I have a feeling we'll see more and more of these in the future as we move towards ubiquitous computing and the IoT. 