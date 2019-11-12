Apart from sensors that measure things, the Astroplant needs 'actuators' to control things like fans and power LEDs. Actuators are 'outputs', components that set things in motion. Many actuators like motors have a high power demand and can not be directly connected to the pins of a Raspberry Pi. For this we need 'relais' or 'drivers'.

## Relay
Used in the standard Astroplant to switch fans on or off. Since fans use motors that run (mostly) with higher voltages and with higher (and often irregular) currents, it is a bad idea to connect these directly to the Pi GPIO. Relais come in different types:
* Mechanical relay
* MOS-FET
* Opto coupler

In this project we use the Grove Relay, which is a mechanical relay. More info can be found [here](http://wiki.seeedstudio.com/Grove-Relay/).
Connect the relay to D16 and use the script relay.py in the folder block3. This script will turn the relay on and off.

You can connect a fan (or a LED) to the relay. Use a red jumper wire to connect the relay with a 5V GPIO pin. Connect the VCC of the fan with the relay. Connect the ground of the relay to a ground GPIO pin. When controlling the relay, you can control the fan.

## Motor driver
Not used in the standard Astroplant, but if you want to control the speed of fans (fast if it is hot and slow if it is cold) you need some kind of control. We often find these also in robots to control speed and steering.
Motor drivers can be bought complete, or you can build your own.
More info...

## LED driver
The Grow LEDs in the Astroplant are similar to motors in that they use way more power than a Pi GPIO can deliver. We also want to control the light intensity, so we need to dim the bright light down to the right value.
More info...

![fading grow LED](https://github.com/sensemakersamsterdam/astroplant_explorer/blob/master/images/animated.gif)

## LCD display
To show status and measurements, the Astroplant has a display. 
The Explorer has a similar display which can be connected to the I2C bus.
If you installed the software for the sensors the script for the LCD display is already there.
You can test the LCD display with the script ... in the directory ...
