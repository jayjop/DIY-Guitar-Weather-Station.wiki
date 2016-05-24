In this section we will take a look at how I built the Weather Station using only parts that can be acquired from any supermarket, Ebay or local DIY store. The Weather Station was built with a budget of £30(GBP).

You can follow these steps when creating your own Weather Station. 

  
Firstly, I found a piece and cut it to size using the measurements 14.2cm x 14.2cm. This ensured that I had enough space for the Breadboard, Arduino, sensors and any cabling could be stored and accessed to with ease. 
 
<a href="http://imgur.com/yQ1ROAs"><img src="http://i.imgur.com/yQ1ROAs.jpg" title="source: imgur.com" /></a>

The piece of wood was then sectioned as seen above. The squared section (measured at 10.3cmx10.3cm) would be where the plastic transparent housing would sit. The two rectangular sections were cut measured and cut to create two openings for the cables to run from the compartment below. 

<a href="http://imgur.com/sObpqly"><img src="http://i.imgur.com/sObpqly.jpg" title="source: imgur.com" /></a>

A second piece of wood was cut into size using the same measurements. This would act as the housing for the Arduino which would sit underneath the sensor compartment. 

_Please note: Any wood you cut using a typical saw may need to be sanded down and smoothed off in order for the piece to sit together comfortably. _

Using super glue I then attached the sections together (as soon above) and cut two more short rectangular (14.2cm x 4cm) blocks to acts as separators between he upper and lower compartments. These were then attached using Velcro tape. This is to ensure I can still access the compartment containing the Arduino without breaking the wood. 

<a href="http://imgur.com/XNgTP9R"><img src="http://i.imgur.com/XNgTP9R.jpg" title="source: imgur.com" /></a>

Next, I attached the Arduino to the bottom section and began attaching the Jumper wires to the Arduino. 

These had to be in a logical colour coded order to ensure the right connections were in place on the Breadboard (situated in the upper compartment).

<a href="http://imgur.com/ZRJgRGP"><img src="http://i.imgur.com/ZRJgRGP.jpg" title="source: imgur.com" /></a>

The colour code is as follows: 

**ANALOGUE PINS:**

1. Orange
2. Blue
3. Green
4. Yellow
5. Orange 
6. Blue
7. Green
8. Yellow


**GROUND:**

1. Black Long
2. Black Short

**5v:**

1. Red Long

**3v3:**

1. Red short



Next, I simply attached the upper compartment to the top of the lower section and gently fed the Jumper cables through the gaps.

The breadboard could then be attached the wood and the cables placed in their relevant sections. 

<a href="http://imgur.com/haRerxx"><img src="http://i.imgur.com/haRerxx.jpg" title="source: imgur.com" /></a>


Once the breadboard was in place I could then start attaching the sensors and relevant resistors to the Breadboard. 

For the PhotoCell (light) sensors I used _6.8K ohm_ resistors. This was found to produce the most stable output from the light sensors. 

Below is a demonstration on how to connect each PhotoCell to the Arduino: <a href="http://imgur.com/Sh0L00Y"><img src="http://i.imgur.com/Sh0L00Y.png" title="source: imgur.com" /></a>


The sensors were connected to the following analogue pins:

_0. Photocell (rainfall)
1. Photocell (rainfall)
2. Photocell (rainfall)
3. Photocell (rainfall)
4. Photocell (rainfall)
5. X
6. Photocell (overall light input)
7. Temperature_

There is a total of 6 light sensors in place. For the first five I simply attached two Jumper-cables in place of the PhotoCell sensors; as these would act as the rainfall sensors which were to be added later. 

The sixth and final PhotoCell was simply placed directly to the Breadboard. This would act as the main light sensor for the overall light of the local weather conditions. 


Next I placed the temperature sensor using the following method: <a href="http://imgur.com/6RNn3wb"><img src="http://i.imgur.com/6RNn3wb.png" title="source: imgur.com" /></a>

_Please note: Be sure not to mismatch the GND and 5v/3v3 connections as this could result in burning out the sensor._

Once all the cables are in place I began creating a transparent surround that could be place over the sensors. This would ensure that no water or other corrosive elements could access the electronic components. 

To create the surround I acquired five pieces of transparent plexiglass. However, I quickly discovered an original box for a GoPro camera that contained a plastic transparent surround. 

With the transparent surround I could then attach the five PhotoCell sensors to the inside of the box. 

To do this I first acquired a scientifically accurate funnel that could be used to measure the sensors at 10ml intervals apart. 

With these measurements I could then space the sensors at equal distances. The sensors were placed onto a strip of electrical tape and glued down to ensure they could not move around in transit. Two Jumper-cables were then soldered onto each sensor that could then be attached to the Breadboard.

<a href="http://imgur.com/ihUQZgw"><img src="http://i.imgur.com/ihUQZgw.jpg" title="source: imgur.com" /></a>

I then used double sided sticky tape placed on the inside of the transparent cover where the sensors could then be attached to. 

<a href="http://imgur.com/XKN5084"><img src="http://i.imgur.com/XKN5084.jpg" title="source: imgur.com" /></a>

Once the sensors were in place the transparent cover could then be placed over the upper compartment and aligned using the oriongal 10.2cm x 10.2 cm measurements made at the beginning of the project. 




