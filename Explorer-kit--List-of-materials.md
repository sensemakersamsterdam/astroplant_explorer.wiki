# List of materials

## Connecting sensors to the Astroplant HAT
![De astroplant HAT](images/sensemakers%20hat.jpg)
* i2c (1) => light intensity sensor
* 12c (2) => lcd display
* i2c (3) => -
* D4 => water temperature sensor
* D5 => button 1
* D6 => button 2
* D7 => button 3
* UART => -
* D16 => relay (fan 1)
* D17 => air temperature and humidity sensor
* D18 => LED (green? : far red in AstroPlant)
* D19 => LED (white) or relay 2 : fan 2 in AstroPlant)
* D20 => LED (red)
* D21 => LED (blue)

## Software / libraries
Open a command line interface and do the following:
1. update: `sudo apt-get update`
1. upgrade: `sudo apt-get upgrade`
1. Change the interface settings:
    1. Type 'sudo raspi-config' and a window will open. 
    1. Choose `5 Interfacing Options`and do the following
        1. enable camera
        1. enable SSH
        1. enable i2C
        1. For serial do the following 1) Enable serial port hardware, click yes. 2) Do not enable login shell, click no.
        1. enable 1-wire
1. install software. Follow the 'git' instruction on this wiki and do `git clone https://github.com/sensemakersamsterdam/astroplant_explorer`

# Learning stuff 
## Block 1: Block Physical Computing
* 3x Grove LED's  (red, green, blue)
* 3x Grove Buttons
* spacers M2x6 (12x) and screws M2x5 (24x) 
* Raspberry Pi Zero WH + SD card + spacers/screws 2.5 mm (4x) 
* Sensemakers Astroplant hat. (for image see below).
* Astroplant Explorer Kit board (.svg file to be added)
* Grove connector wires

## Block 2: Sensors
* Grove DHT22 (for air temperature and humidity)
* DS18B20 (for water temperature) with Grove connector
* BH 1750 (for light intensity) with Grove to Dupont (female) wire
* MH-Z19B (for CO<sub>2</sub>)
* spacers M2x6 (5x) and screws M2x5(10x)
* small tiewrap (for attaching CO<sub>2</sub> sensor to board)
* jumper wires and grove connector wires 

## Block 3: Actuators
* LCD screen 16x2 with i2c backpack + spacers/screws 2.5 mm (4x)
* Grove mechanical Relay (optional) 
* Grove Optocoupler MOSFET Relay (optional)
* Grove connector wires and Grove to Dupont (female) wire





 