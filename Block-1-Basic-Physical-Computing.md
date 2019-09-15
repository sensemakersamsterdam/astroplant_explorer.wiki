We connect LEDs and buttons to the same GPIO pins as with the ‘official’ Astroplant:
* LED Red on D20
* LED Blue on D21
* LED Far Red (or whatever color you have) on D18
* Button 1 (SW1) on D05
* Button 2 (SW2) on D06
* Button 3 (SW3) on D07

## LED: a Light Emitting Diode
LEDs have become quite popular light sources, since they are much more power efficient than classic light bulbs. There are a few things practical to know when using LEDs in circuits:
* LEDs work only one way: there is a "+" (anode) and a "-" side (cathode), long leg is +, short leg is – (with flat spot)

![image LED from Wikipedia](https://github.com/sensemakersamsterdam/astroplant_explorer/blob/master/images/LED%2C_5mm%2C_green_(en).svg)

(image form WikiPedia by Inductiveload - Own work by uploader, drawn in Solid Edge and Inkscape., Public Domain, https://commons.wikimedia.org/w/index.php?curid=6431789)
* LEDs have a low resistance and behave different from light bulbs. When more voltage is applied, the voltage drop remains constant: manufacturers specify this voltage drop as 'Forwarding Voltage'. To restrict the current through the LED we need an additional resistor. Otherwise a high current may damage the LED or even your Pi. Apart from a forwarding voltage manufacturers specify the power (mW) of forwarding current (mA) of LEDs. If a LED has a forwarding current of 15mA and a forwarding voltage of 1.7V you can calculate the value of the resistor you need: since the Pi sullies 3.3 Volt and 1.7 Volt will drop over the LED, we need a resistor of (3.3 - 1.7)Volt/ 15 mA = 106 Ohm.
(common used values of resistors for simple LEDs on 3.3 Volt: Red 91 Ohm, Green, Yellow or Orange 60 Ohm, Blue none)

First we play around to make one LED light up: 
* Connect LED to D20
* Write a python script LED.py to blink the LED or look [here](https://github.com/sensemakersamsterdam/astroplant_explorer/blob/master/block%201/LED.py).

For more background look at:
[https://thepihut.com/blogs/raspberry-pi-tutorials/27968772-turning-on-an-led-with-your-raspberry-pis-gpio-pins](https://thepihut.com/blogs/raspberry-pi-tutorials/27968772-turning-on-an-led-with-your-raspberry-pis-gpio-pins)

## Button: switch temporary make
* pull-up and pull-down resistors
* debouncing

Here we connect a button to use it as input.
Connect button to D05
Write a python script to use a button as input or us [this](https://github.com/sensemakersamsterdam/astroplant_explorer/blob/master/block%201/switch.py) code.
Then adapt this python script to switch the LED we connected earlier on and off to make it into something like [this](https://github.com/sensemakersamsterdam/astroplant_explorer/blob/master/block%201/switchLED.py).

For more background look at:
[https://www.cl.cam.ac.uk/projects/raspberrypi/tutorials/robot/buttons_and_switches/ ](https://www.cl.cam.ac.uk/projects/raspberrypi/tutorials/robot/buttons_and_switches/ )

## PWM: pulse width modulation
* way to realize a voltage between 0 and 3.3 Volt
* difference between hardware and software PWM

Write a python script to change the intensity of a LED between 20 and 100 percent (and back) (or copy the code [here](https://github.com/sensemakersamsterdam/astroplant_explorer/blob/master/block%201/pwmLED.py)).

For more background look at:
[https://www.mbtechworks.com/projects/raspberry-pi-pwm.html ](https://www.mbtechworks.com/projects/raspberry-pi-pwm.html )

## Challenge 1
Build a circuit with 1 LED and 3 buttons: one button is on/off, second used to increase light, third to decrease light.