We connect LEDs and buttons to the same GPIO pins as with the ‘official’ Astroplant:
* LED Red on D20
* LED Blue on D21
* LED Far Red (or whatever color you have) on D18
* Button 1 (SW1) on D05
* Button 2 (SW2) on D06
* Button 3 (SW3) on D07

## LED: a Light Emitting Diode
* LED work only one way (anode / cathode), long leg is +, short leg is – (with flat side of bulb)
* LED need an additional resistor to restrict current (on 3.3 Volt: Red 91 Ohm, Green, Yellow or Orange 60 Ohm, Blue none)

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