# Capacitive Sensors \ Touch of Magic

Capacitive sensors are devices used to specifically detect touch inputs (although they can detect a host of other objects, including non-conductive ones). They basically measure the capacitance created between the sensor and the target (usually a finger or a hand). For the workshop, we used Adafruit's CAP1188 sensor that can detect up to 8 inputs simultaneously. We played around with the sensors initially to get to grips with them, then we tried to figure out how to use them in novel interactions. 

Our brief was to figure out two interactions, one at the finger level and one at the body level. I figured that I would make the following interactions  
* **9Key Pad** - One interesting application of the multiple sensors I thought was to multiplex them to exponentially increase the sensor resolution. If multiplexed, a capacitive sensor with n inputs can theoretically be used to detect (2^n - 1) points. The 9Key Pad sensor was a workbench to figure out if it was indeed possible and accurate.
* **Wave Controller** - The Microsoft Kinect with its Depth Camera and Computer Vision could figure out various human motions and use them as inputs for games, but can something like that be done much cheaper and in a DIY Fashion? The body level interaction aimed to use the capacitive sensors as inputs for hand waves to control a game.   


## 5 Key Atmel Sensor vs 8 Key Adafruit Sensor
I had the initial idea of multiplexing sensor inputs so that I can go beyond the 8 key limit of the Adafruit sensor, so I actually took the 5 Key Atmel Sensor home, since it should theoretically detect among (2^5 - 1) touchpoints. Big mistake. 
Turns out the 5 Key Atmel can detect only one input at a time, so the inputs couldn't be multiplexed. This pretty much capped the input limit to 5. Moreover, my next interaction, which was to detect hand wave inputs, would work better if it could smoothly detect waves. With no option to detect multiple inputs, the wave detection was **choppy**, rendering it pretty much useless. I decided to turn in the 5 Key Sensor to get the 8 Key one and try the same. 

## Implementation
### 9 KeyPad
![Image of Yaktocat](https://photos.app.goo.gl/XgnGRGujkFBpr1dj1)