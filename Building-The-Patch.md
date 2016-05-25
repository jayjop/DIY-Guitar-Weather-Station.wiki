During the initial stages of development readings from the patch _york main.pd'_ was used in place of the Weather Station.

The patch was created using _PD-extended 0.43.4_ which can be located here: https://puredata.info/downloads/pd-extended


 

**Tenor Scales**

<a href="http://imgur.com/WHPsncg"><img src="http://i.imgur.com/WHPsncg.png" title="source: imgur.com" /></a>

This sub-patch contains all of the scales used by the tenor oscillator. The bang is sent out to trigger the tables when the user starts the sequencer. 
 
**Tenor MIDI note generator**

<a href="http://imgur.com/iq5d7uz"><img src="http://i.imgur.com/iq5d7uz.png" title="source: imgur.com" /></a>

_metro_ is used to trigger the notes read by _tabread_. The velocity is patched to enable the user to switch between 'static', 'Random or 'light' control. The _metro_ object can be altered using the _hslider_ located on the main control section of the patch. _moses_ is used to smooth the numbers and prevent repetition.


**Tenor scale selector for major and minor ** 

<a href="http://imgur.com/iYeLdeE"><img src="http://i.imgur.com/iYeLdeE.png" title="source: imgur.com" /></a>


_receive scale control_ receive data from the _hslider_ located in the main control section. This determines what range of tables _tabread_ will receive. _receive light1_ is used to determine major or minor scales. This is done by using the _< 0.6_ and _> 0.6_ objects that both determine where the bang is sent to. The bang is first sent to the _gate_ located above _Set Xmajor_ objects. The temperature then determines which outlet the bang will be sent to and these are sent to both the major and minor tables. The light output determines if the _gate_ object will open or close (depending on the threshold) to either the major or minor _set_.


**Tenor scale selector for pentatonic and lydian**

<a href="http://imgur.com/P0pj725"><img src="http://i.imgur.com/P0pj725.png" title="source: imgur.com" /></a>

This operates int he same way as the 'Tenor scale selector for major and minor' section of the page. 
 

**Tenor oscillator**

<a href="http://imgur.com/k6K9Rqm"><img src="http://i.imgur.com/k6K9Rqm.png" title="source: imgur.com" /></a>

The notes are received from _receive poly_ and the velocity is taken from _receive poly2_. The rain input controls the amount of Attack. In order for the ADSR to work in conjunction with the series of changing notes, a _bang_ had to be set up to turn the note on and off. The delay time on the _bang_ sent to the off is set by the tempo. 


**Bass scales**

<a href="http://imgur.com/lHGMLoK"><img src="http://i.imgur.com/lHGMLoK.png" title="source: imgur.com" /></a>

These are set to an octave lower than the tenor scales. See 'Tenor scales'.


**Bass scale selector for pentatonic and lydian**

<a href="http://imgur.com/AVZOHp6"><img src="http://i.imgur.com/AVZOHp6.png" title="source: imgur.com" /></a>

See 'Tenor scale selector for major and minor'

**Bass scale selector for major and minor and MIDI note generator**

<a href="http://imgur.com/CzHODdU"><img src="http://i.imgur.com/CzHODdU.png" title="source: imgur.com" /></a>

See both 'Tenor scale selector for major and minor' and 'Tenor MIDI note generator'

**Bass oscillator**

<a href="http://imgur.com/3yAZQyT"><img src="http://i.imgur.com/3yAZQyT.png" title="source: imgur.com" /></a>
 
See 'Tenor oscillator'

**Guitar effects processor**

<a href="http://imgur.com/xfx2d4Y"><img src="http://i.imgur.com/xfx2d4Y.png" title="source: imgur.com" /></a>

The guitar effects processor is set using an _clip~_(overdrive), _compressor~_, _freeverb~_ and _delwrite~ _delread~_ objects. These are individually manipulated using the weather control inputs. In this instance rain input controls either Delay or Reverb (set form the main control section), the light controls the amount of Overdrive and the temperature controls the amount of compression. 

 
**Temperature conversion**

<a href="http://imgur.com/5CYeCby"><img src="http://i.imgur.com/5CYeCby.png" title="source: imgur.com" /></a>

The temperature input needed to be converted into Celsius using the following formula: 

Voltage at pin in milliVolts = (reading from ADC) * (5000/1024) 
This formula converts the number 0-1023 from the ADC into 0-5000mV (= 5V)
Centigrade temperature = [(analog voltage in mV) - 500] / 10


**Rain sensor conversation**

<a href="http://imgur.com/dYwClGB"><img src="http://i.imgur.com/dYwClGB.png" title="source: imgur.com" /></a>

The incoming data from the five PhotoCells needed to be both stable and corrected in order to compensate for current light conditions in the local area (as these would fluctuate drastically depending on where the station is located). The _<_ objects are set using their subsequent light input reading. This will prevent the light from outputting a bang until the reading drops below the subsequent input reading. 


