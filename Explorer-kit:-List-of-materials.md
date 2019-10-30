# List of materials

## Block 1: Block Physical Computing
* 3x Grove LED's  (green, red, white)
* 3x Grove Buttons
* spacers M2x6 (12x) and screws M2x5 (24x) 
* LCD screen 16x2 with i2c backpack + spacers/screws 2.5 mm (4x)
* Raspberry Pi Zero WH + SD card + spacers/screws 2.5 mm (4x) 
* Sensemakers Astroplant PCB. (Discription to follow).
* Astroplant Explorer Kit board (.svg file to be added)
* connectors / jumper wires

## Block 2: Sensors
* Grove DHT22 (for air temperature and humidity)
* DS18B20 (for water temperature)
* BH 1750 (for light intensity)
* MH-Z19B (for CO2)
* spacers M2x6 (5x) and screws M2x5(10x)
* small tiewrap (for attaching CO2 sensor to board)
* connectors / jumper wires

## Software / libraries

1. Update: sudo apt-get update
1. Upgrade: sudo apt-get dist-upgrade
1. enable interface settings: camera, SSH, SPI, i2C, 1-wire (check!)
1. install the grove library. See [grove website](http://wiki.seeedstudio.com/Grove_Base_Hat_for_Raspberry_Pi_Zero/#software)
1. install astroplant libraries step 6 and 7: https://astroplant.gitbook.io/join-mission/astroplant-software/building-your-software-from-scratch
1. install block 1: git clone https://github.com/sensemakersamsterdam/astroplant_explorer

## Connecting sensors to the Astroplant HAT
![De astroplant HAT](https://github.com/sensemakersamsterdam/astroplant_explorer/blob/master/images/sensemakers%20hat.jpg)
* i2c (1) => light intensity
* 12c (2) => lcd
* i2c (3) => -
* D4 => water temp
* D5 => button 1
* D6 => button 2
* D7 => button 3
* UART => -
* D16 => relay
* D17 => DHT
* D18 => -
* D19 => LED (white)
* D20 => LED (red)
* D21 => LED (green)

 