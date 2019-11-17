# List of materials

## Block 1: Block Physical Computing
* 3x Grove LED's  (green, red, white)
* 3x Grove Buttons
* spacers M2x6 (12x) and screws M2x5 (24x) 
* LCD screen 16x2 with i2c backpack + spacers/screws 2.5 mm (4x)
* Raspberry Pi Zero WH + SD card + spacers/screws 2.5 mm (4x) 
* Sensemakers Astroplant PCB. (for image see below).
* Astroplant Explorer Kit board (.svg file to be added)
* jumper wires and grove connectors

## Block 2: Sensors
* Grove DHT22 (for air temperature and humidity)
* DS18B20 (for water temperature)
* BH 1750 (for light intensity)
* MH-Z19B (for CO<sub>2</sub>)
* spacers M2x6 (5x) and screws M2x5(10x)
* small tiewrap (for attaching CO<sub>2</sub> sensor to board)
* jumper wires and grove connectors 

## Block 3: Actuators
* Grove Optocoupler Relay (mosfet relay)
* Grove Relay (mechanical relay) (optional)
## Software / libraries

1. update: sudo apt-get update
1. upgrade: sudo apt-get upgrade
1. enable interface settings: camera, SSH, SPI, i2C, 1-wire. For serial do the following 1) Do not enable login shell, click no 2) enable serial port hardware, click yes.
1. install astroplant libraries step 6 and 7: https://astroplant.gitbook.io/join-mission/astroplant-software/building-your-software-from-scratch
1. install software: git clone https://github.com/sensemakersamsterdam/astroplant_explorer

## Connecting sensors to the Astroplant HAT
![De astroplant HAT](https://github.com/sensemakersamsterdam/astroplant_explorer/blob/master/images/sensemakers%20hat.jpg)
* i2c (1) => light intensity sensor
* 12c (2) => lcd display
* i2c (3) => -
* D4 => water temperature sensor
* D5 => button 1
* D6 => button 2
* D7 => button 3
* UART => -
* D16 => relay (fan 1)
* D17 => DHT air temperature and humidity sensor
* D18 => LED (green? : far red in AstroPlant)
* D19 => LED (white) or relay 2 : fan 2 in AstroPlant)
* D20 => LED (red)
* D21 => LED (blue)

 