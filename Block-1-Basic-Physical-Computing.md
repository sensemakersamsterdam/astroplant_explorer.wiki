We connect LEDs and buttons to the same GPIO pins as with the ‘official’ Astroplant.

We use the Grove System for our connectors:
* LED Red on D20
* LED Blue on D21
* LED Far Red (or whatever color you have) on D18
* Button 1 (SW1) on D05
* Button 2 (SW2) on D06
* Button 3 (SW3) on D07

Before using Grove, make sure the grove.py library is installed. See [here](http://wiki.seeedstudio.com/Grove_Base_Hat_for_Raspberry_Pi_Zero/#software). 

## LED: a Light Emitting Diode
LEDs have become quite popular light sources, since they are much more power efficient than classic light bulbs. There are a few things practical to know when using LEDs in circuits:
* LEDs work only one way: there is a "+" (anode) and a "-" side (cathode), long leg is +, short leg is – (with flat spot)

![image LED from Wikipedia](https://github.com/sensemakersamsterdam/astroplant_explorer/blob/master/images/LED%2C_5mm%2C_green_(en).svg)

_(image form WikiPedia by Inductiveload - Own work by uploader, drawn in Solid Edge and Inkscape., Public Domain, https://commons.wikimedia.org/w/index.php?curid=6431789)_
* LEDs have a low resistance and behave different from light bulbs. When more voltage is applied, the voltage drop remains constant: manufacturers specify this voltage drop as 'Forwarding Voltage'. To restrict the current through the LED, we often use an additional resistor. Otherwise a high current may damage the LED or even your Pi. Apart from a forwarding voltage manufacturers specify the power (mW) and/or forwarding current (mA) of LEDs. If a LED has a forwarding current of 15mA and a forwarding voltage of 1.7V you can calculate the value of the resistor you need: since the Pi supplies 3.3 Volt and 1.7 Volt will drop over the LED, we need a resistor of (3.3 - 1.7)Volt/ 15 mA = 106 Ohm.
(common used values of resistors for simple LEDs on 3.3 Volt: Red 91 Ohm, Green, Yellow or Orange 60 Ohm, Blue none)
Grove LED-components have a resistor that you can adjust by turning a screw: if you put in a LED, just switch it on an turn the intensity to a nice bright value.

First we play around to make one LED light up: 
* Connect LED to D20 (colour does not really matter but in the Astroplant D20 is for the red LEDs).
* Write a python script LED.py to blink the LED or look [here](https://github.com/sensemakersamsterdam/astroplant_explorer/blob/master/block%201/LED.py).

For more background look at:
[https://thepihut.com/blogs/raspberry-pi-tutorials/27968772-turning-on-an-led-with-your-raspberry-pis-gpio-pins](https://thepihut.com/blogs/raspberry-pi-tutorials/27968772-turning-on-an-led-with-your-raspberry-pis-gpio-pins)

## Buttons (switches).
We will use buttons in the Astroplant to trigger processes like shut-down or reboot (the Astroplant will run headless, and Raspberry Pis don't like to be switched of by just pulling the plug.)
The buttons are 'push buttons' that temporarily make a contact. With buttons a few things are practical to know: 
* When you make or brake a contact the electric charge on a pin will not automatically disappear. A computer expecting 0V or 3.3V may get something in between. This may cause all kinds of strange behaviour. The solution is to use a resistor to leak the remaining charge away. When a pin is normally 3.3V (high) and we connect it to 0 (low), we want to 'pull it up' when we release it. When it is 0 and we temporarily make it 3.3V we pull it down as soon as it is released to 0. We can use physical resistors for this, but many devices (Raspberry Pi, Arduino) have internal resistors that you can use from software. (These pull-up or pull-down resistors have always very high values like 1 MegaOhm, since you do not want to leak much current all the time, and the amounts of charge are actually very small)
* Debouncing: when a switch closes it might (mechanically) vibrate and actually switches a couple of times. Computers that read a value might get confused, and it is important to get a stable reading. This can be solved physically with a capacitor (filtering away the spikes), or in software (by reading a couple of times and not starting action before the status of the switch is stable).

Here we connect a button to use it as input.
Connect button to D05
Write a python script to use a button as input or us [this](https://github.com/sensemakersamsterdam/astroplant_explorer/blob/master/block%201/switch.py) code.
Then adapt this python script to switch the LED we connected earlier on and off to make it into something like [this](https://github.com/sensemakersamsterdam/astroplant_explorer/blob/master/block%201/switchLED.py).

For more background look at:
[https://raspberrypihq.com/use-a-push-button-with-raspberry-pi-gpio/](https://raspberrypihq.com/use-a-push-button-with-raspberry-pi-gpio/)

## PWM: pulse width modulation
The pins on a Raspberry Pi are all digital: they are either High (3.3V) or Low (0V.). So if we need to dim a LED we can not just adjust the voltage. One trick to get the same result is to switch a pin very quickly: If the voltage is 3.3V for half the time and 0V for the other time, the average Voltage is 3.3 / 2 = 1.65 Volt. If you do it slow you will notice the flickering, but quick (100 times per second (100Hz)) you will not. A few practical things:
* In the standard software libraries for the Pi, there are already ways provided to do PWM. You have to specify the switching frequency and the 'duty cycle' (the percentage the thing is 'on')
* When you read about PWM you may notice there is a difference between software and hardware PWM: With software PWM the main processor is involved with the switching (so since it also has to do other things this might go not as smooth), with hardware PWM there are dedicated circuits that control the switching.

Write a python script to change the intensity of a LED between 20 and 100 percent (and back) (or copy the code [here](https://github.com/sensemakersamsterdam/astroplant_explorer/blob/master/block%201/pwmLED.py)).

For more background look at:
[https://www.mbtechworks.com/projects/raspberry-pi-pwm.html ](https://www.mbtechworks.com/projects/raspberry-pi-pwm.html )

## Challenge 1
Build a circuit with 1 LED and 3 buttons: one button is on/off, second used to increase light, third to decrease light.