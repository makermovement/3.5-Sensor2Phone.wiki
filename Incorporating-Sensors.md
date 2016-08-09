Here we explore ways to use the TRRS pin of the audio jack to connect sensors to the phone.
<br>

## LDR
It can be taken in via the astable mode of the timer circuit and the resistance variation is converted to frequency variation. In the same way you can measure any other resistance based measurements.
<br>

## Capacitance
It can be measured either using the timer circuit or directly like the condenser mic.
<br>

## Analog voltage
This can be given to the control voltage pin of the timer circuit. You can do analog temperature measurement.
<br>

## Ultrasonic sensor
Generate the trigger via astable timer circuit and take the echo directly into mic of the TRRS. The sound card differentiates the signal to remove any DC bias. So when you give a square wave, the positive edge acts like a positive impulse that can be seen in the time domain plot of the mic input. The negative edge acts as a negative impulse. The time between subsequent positive and negative impulses gives the pulse width that's directly proportional to the distance in case of the ultrasonic sensor.
Also if you play back the sound capture by the audio jack, you can hear difference in the sound for different distances.
<br>

## Piezo
![](http://i.imgur.com/9AjLVM8.jpg)
You can directly connect it between the mic and the ground of the TRRS and you can play or back via a speaker.
<br>

## ECG electrodes
Yes you can connect them too between mic and the ground. You might need an additional amplifier like an lm324 OP-AMP.
<br>

