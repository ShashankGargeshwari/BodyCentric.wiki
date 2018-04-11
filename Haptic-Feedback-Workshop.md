# Haptic Motors / Can you feel it? 

## Haptic Motors
Haptic Motors are electrical components that produce a "Force Feedback", or the sensation of force. The most common use of these motors would be to produce vibrations, like in cell phones, gamepads and of course, vibrators. These motors achieve vibrations mostly in two ways - 
* An eccentric rotating mass vibration motor (ERM)
* A linear resonant actuator (LRA) 
For this workshop, we worked with an LRA haptic device and Adafruit's DRV2605L Haptic Driver. The Haptic Driver provides services to turn the Haptic Device on or off, along with a library of effects that the device it can perform. 

## Initial Setup 
The Haptic Device, the Haptic Driver, and the Arduino Board were hooked up in the manner shown below. The wires on the Haptic Device were extended so as to make it easier to place on different parts of the body. 

<a href="url"><img src="https://drive.google.com/uc?id=10zjgpU2Q8iVGYMUqC0fqotDTIOCi00RyZw" align="middle" height="480" ></a>

## External Anxiety
I figured the vibration of the Haptic Device felt like a heartbeat. So, I wanted to see if I could simulate the feeling of a heartbeat by placing the Haptic Device on the chest right above where the heart is.    
Out of the 128 effects offered by DRV2605L, Effect Number 10 (Double Click - 100%) simulated the feeling of a heartbeat perfectly.     

Placing the Haptic Device over the chest and simulating the heartbeat within the range of 60 to 180 felt genuine. In fact, faster heart rates induced a slight sense of unease very similar to anxiety. Affect through physical stimulation if you will. 

## Hooking it up to processing
To control the rate manually, I made a simple processing sketch that allows the setting of the heart rate with the use of a mouse pointer. The heart rate was mapped to the horizontal position of the mouse pointer. It also displays the current heart rate. The sketch then outputs this heart rate to the Arduino Board over the Serial Connection. 

## Final Output 

[![IMAGE ALT TEXT HERE](https://img.youtube.com/vi/5yV0YiH6aSQ/0.jpg)](https://www.youtube.com/watch?v=5yV0YiH6aSQ)

The video above shows the rudimentary setup that allows setting a heart rate to the haptic motor. The same pipeline can be used to control and coordinate the heart rate in other applications, including movies and video games, or even music. I plan on further expanding on this initial prototype and incorporate it in one of the previously mentioned media to determine its efficacy.
