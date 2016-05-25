
The first thing you need to do before opening the _'DIY Guitar Weather Station_James Prosser.pd'_ patch is that you must first open the connection between the Arduino and PD-extended. 

To do this simply open the _'Pduino-0.5 2.zip'_ folder and locate the _'DIY GWS Arduino Patch.pd'_ patch. Once opened, navigate to the serial port switch and select the serial port of the Arduino (by default this should be '01'). 

<a href="http://imgur.com/AXw5uTh"><img src="http://i.imgur.com/AXw5uTh.png" title="source: imgur.com" /></a>

Open the serial port and navigate to the 'pd old analogue/digital controls' object and highlight analogue pins 0-7.

<a href="http://imgur.com/gVF86Bi"><img src="http://i.imgur.com/gVF86Bi.png" title="source: imgur.com" /></a>
<a href="http://imgur.com/N4hWpOc"><img src="http://i.imgur.com/N4hWpOc.png" title="source: imgur.com" /></a>

Now you're all set to use the Weather Station. 

Firstly, open the patch 'DIY Guitar Weather Station_James Prosser.pd' and navigate to the upper left corner where you will find the main controls to operate the Weather Station. 

<a href="http://imgur.com/uStiX73"><img src="http://i.imgur.com/uStiX73.png" title="source: imgur.com" /></a>

Here you are able to set the tempo, the overall volume of the Guitar and both Tenor and Bass instruments.

To the right of this section you have a variety of options to alter the the way in which the patch will react with Weather Station. 

<a href="http://imgur.com/MSyYfkM"><img src="http://i.imgur.com/MSyYfkM.png" title="source: imgur.com" /></a>

You have four different options. You must select one option per selection box in order for the patch to operate. 

**SCALE TYPE**: Changes between using a Major and Minor scales or Pentatonic and Lydian scales.

**SCALE CONTROL**: The scales will run in either SEQUENCE or RANDOM
 
**VELOCITY CONTROL**: The velocity of the instruments can be set to STATIC, LIGHT INPUT or RANDOM.   

**GUITAR CONTROL**: This sets how the rain measurement will affect the guitar. You can choose between DELAY or REVERB.

_Don't forget to set your 'audio settings' to their relevant inputs and outputs._

_Don't forget to turn the DSP on!_


Once you have set the above settings simply press START SEQUENCER:

<a href="http://imgur.com/Jv946wK"><img src="http://i.imgur.com/Jv946wK.png" title="source: imgur.com" /></a>

To stop the sequencer simply click STOP SEQUENCER:

<a href="http://imgur.com/PUd8IBb"><img src="http://i.imgur.com/PUd8IBb.png" title="source: imgur.com" /></a>


And that's it! Play around with different settings and modes. You can even change the state of the Weather Station by artificially changing the local temperature. 

A few examples include: Using a hairdryer to change the temperature, using a blanket over the Weather Station to change the light, pour a cup of water (or use a watering can) over the rain catchment area to simulate rainfall.   