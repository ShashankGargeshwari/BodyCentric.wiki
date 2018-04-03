# E-Textiles / Second Skin

## About E-Textile 
E-Textiles are textiles that can support and be part of electronic circuits that greatly increase the possibility of having innovative new fashion and utility. E-Textile are usually conductive and also have various other physical and electronic characteristics that can be utilized to sense and react to Users. One prominent characteristic of the E-Textiles we used is resistance, and how resistance changes with various stresses and strains the fabric are exposed to. Resistance is a good property to play with since it requires no active power source to drive it. It changes regardless, and relatively weak power sources can be used to detect these changes. 

## MultiMeter Test
A multimeter was used to test the various resistance values of textiles when they were activated and not activated. The range of resistance used in the multimeter is also mentioned. 
![ALT TEXT](https://github.com/ShashankGargeshwari/BodyCentric/blob/master/SpankMeter/WikiData/ResistanceMultimeterTests.png)

## Arduino Test
NA :(

## Sensor Construction
I constructed a pressure ring using Velostat. The ring was constructed by sandwiching a strip of Velostat between Conductive Tape and Foam. The small width meant that it can be wrapped around like a ring and activated by making a fist. In fact, the Resistance Values of Velostat were recorded using this apparatus. 

I figured that since the resistance of the ring dropped to almost zero (a magnitude of a 100 in actuality), I could rig it up in series with a 3.3V power supply and an LED to create a basic dimming/brightening circuit without the intervention of Arduino code. I used 3.3V because any higher power supply would require an additional resistor to prevent the LED from burning out. See the results below : 

[![IMAGE ALT TEXT HERE](https://img.youtube.com/vi/HEKN0tahqVY/0.jpg)](https://www.youtube.com/watch?v=HEKN0tahqVY)

## Spank Meter
A lot of applications I thought up that used superfluous, like a sensor that can detect if a clothing item is too tight a fit. Without any leeway being made in this matter, I had a chat with a friend about the same, which led to the birth of the SpankMeter. The SpankMeter is a patch of E-Textile that in an ideal case will be hooked up to a small circuit that is worn on underwear during sex/foreplay. The sensor records the force of a spank and would ideally acknowledge high scores. Superfluous as it is, it adds an element of fun to such interactions, and I presume that it would very much be a trend in E-Textiles. Today's superfluous is tomorrow's necessity. 

To start off, I made a thin Velostat pressure (or in this case, pleasure? Amiright?) sensor made of conductive thread, Velostat and Insulation Tape. This was hooked up to a voltage divider to measure resistance upon activation/ a spank. The setup is shown below 

<a href="url"><img src="https://drive.google.com/uc?id=1Vqt3VLxuDiMW3_k6OHPuQXtIOyh1R_Xmhg" align="middle" height="480" ></a>

Now, I had to differentiate between normal resistance and spank-resistance. For this, I checked the values being thrown by the sensor and created a threshold. Only pressure above this resistance was considered a spank. I also wrote a little code so that the Arduino Board would only spit out the highest value in the activation-phase-curve (the curve plotted by the sensor pre, in and post spank). This would be picked up by a Processing which could then use it accordingly. Here's a video rundown of the same 

[![IMAGE ALT TEXT HERE](https://img.youtube.com/vi/3bj4PsAs1Yw/0.jpg)](https://www.youtube.com/watch?v=3bj4PsAs1Yw)

Right now, the code displays a heart everytime the sensor is spanked. Future versions could have variations of the same based on the force of the spank. See the final results here

[![IMAGE ALT TEXT HERE](https://img.youtube.com/vi/HFA9WKM2cgg/0.jpg)](https://www.youtube.com/watch?v=HFA9WKM2cgg)

## Reading Response / Democratizing tech
E-Textiles have humongous potential as a product
* Everyone wears clothes
* Clothing is very personal to people, and an important part of their identity
* Clothing is in constant proximity of our bodies

This utility is of course from the perspective of the end user, but what about the Makers? In such a case, E-Textiles still holds up quite well because 
* They are personalizable 
* They allow Makers to work with technology through known rhetorics (in this case, sewing)
* They appeal to female audiences, who historically haven't shown much inclination towards cold tech.

The two papers outline these facts by recognizing how the use of e-textiles have gotten a diverse crowd to get their hands dirty with electronics and programming. E-Textiles is also an interesting meeting ground between Art, Design, and Tech, with a little bit of each for everyone. This allows multiple points of entry into learning teach, like Designers learning about Programming and Electronic Engineers learning stitching and sewing. Having this middle ground allows a variety of folks with all sorts of tasted engage with each other in a community experience that the Maker movement is driving. 

I personally loved the fact that I could make tech that is not merely a gadget, but something I could wear as well. It fuses my love for outrageous fashion and programming alike. I would love to take an e-textile kit back to Mom and see what she thinks of it. 

Here's to a future where Grandmothers knit lovely Christmas sweaters for their kids, then infuse these sweaters with LEDs, Stretch Detectors and a dash of good old C to make something truly special. 
