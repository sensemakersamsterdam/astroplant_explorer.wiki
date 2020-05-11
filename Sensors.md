The Explorer kit uses the same basic sensors as the 'real' Astroplant. We also use the exact same software libraries to be as compatible as possible. Off course the Explorer is meant to experiment so there is plenty of room to add different sensors (to compare them with the standard ones or investigate other aspects.)
Standard are:
* DHT22 for air temperature and humidity (alternative BME280)
* DS18B20 for water temperature
* BH 1750 for light intensity
* MH-Z19B for CO<sub>2</sub>


## General 
Before we start with connecting specific sensors, it might be good to give some general background, especially if you are new to electronics and sensors. [Otherwise you might skip this General part] We will make this into a short video soon, so it will be less reading.

It is handy to know that there are **analogue** and **digital** sensors. An Arduino has both analogue and digital pins, a Raspberry Pi only digital ones. 
Analogue sensors often have 3 pins: **Vin** (the 3.3 Volt or 5 Volt an Arduino is supplying), **Ground** and a **Signal** pin which outputs a voltage between Vin and 0. To understand how this works we build a simple example: a light sensor.

For that, we use a photoresistor. With a multi-meter we measure its resistance when dark (3.9 Mega Ohm) and in very bright light (130 Ohm). Notice the large difference. Resistance is easy to measure with a multi-meter, but not directly with an Arduino. We need a voltage divider for that. We connect one leg of the photo resistor to the 5Volt of an Arduino, the other leg to one leg of a resistor of 1 kilo Ohm and the second leg of the resistor to Ground on the Arduino. Now with Ohms law we can calculate the voltage drop over the photoresistor and that over the resistor. If we put a multi-meter over one of those, we can check our calculations. 

If we use a simple Arduino sketch to measure the analogue pin voltage you will see a value between 0 and 1023. An Arduino has 8-bit analogue to digital convertors on all of its analogue pins. These will present a voltage as a fraction of the supply voltage. (An 8-bit number can have 2^8 values, so is in range between 0 and 1023). A value of 255 means 255/1023 * Vin = 0.25 Vin. If we have a real light-meter we can correlate our measurements to the meter readings in Lux, calculate the necessary coefficients for a conversion formula, adapt the script to output Lux instead of Volt and we have built our first meter! 

If we want to use an analogue sensor on a Raspberry Pi, we will need a external Analogue to Digital converter like http://wiki.seeedstudio.com/Grove-I2C_ADC/  This 12 bit ADC has 2^12 = 4096 values, so it has a much higher resolution than the standard Arduino 8-bit ones. 

Digital sensors need to communicate with the computer in a different way than analogue ones. Digital pins can be only 0 or 1, not something in between. However, we have seen that computers can switch very quickly and basically the communication between sensor and computer is a bit like Morse code. The computer sends an instruction and the sensor communicates the result back. This is called ‘serial’ communication. Through the years many protocols have been developed. The Astroplant is using several. Before we look at the specific sensors of the Astroplant we look quickly at one: i2c.

The i2c protocol is very popular and uses 4 wires: VCC and Ground (the 3.3 and 0 Volt power supply), a ‘data’ wire and a ‘clock’ wire. If we think about serial communication as a kind of ‘Morse’, we know of Morse that it is a challenge to find out at what speed someone is sending and where message parts start. The clock line provides a ‘beat’ for that, so the receiver does not have to guess. In practice communication protocols are a bit more compact and with that more cryptic than sending out nicely readable commands in plain English, but you will get the concept.

## DHT22
The AstroPlant is using a DHT22 sensor to measure air temperature and humidity. The (white) DHT22 is a more ‘pro’ version, there is also a cheaper but less accurate (blue) version: the DHT11. 

The DHT22 sensor should be connected to D17. The sensor uses 3 wires: power, ground and a digital input. Communication between sensor and the Raspberry Pi is done via One Wire protocol which has to be enabled in the Rasp-config.  (for more information how to do that see [here](https://www.raspberrypi-spy.co.uk/2018/02/enable-1-wire-interface-raspberry-pi/ ))

For the DHT22 we use a Python library from Adafruit. To download and install, use the following command: 

`$ sudo pip3 install Adafruit_DHT`

Use the script "[DHT22.py](https://github.com/sensemakersamsterdam/astroplant_explorer/blob/master/learning_stuff/DHT22.py)" to test your sensor. Be aware that the DHT22 might sometimes give an erroneous value.

For more information you can also look at [https://learn.adafruit.com/dht](https://learn.adafruit.com/dht) and [https://github.com/adafruit/Adafruit_Python_DHT](https://github.com/adafruit/Adafruit_Python_DHT) 

## BME280
Alternatively you can also use a BME280 sensor to read air temperature, humidity and pressure. This sensor is not standard in the official Astroplant Maker kit, but it is supported in its software. Because it is more reliable, precise and cheaper, it is in some Explorer kits instead of the DHT22.

The BME280 sensor is an i2c sensor, so you can connect it with 4 wires to one of the i2c connectors. (Black=GND, Red=VCC, White=SDA, Yellow=SCL)

You can test the software with [bme280.py](https://github.com/sensemakersamsterdam/astroplant_explorer/blob/master/learning_stuff/bme280.py)

## DS18B20

The DS18B20 sensor should be connected to D4. This is our sensor for measuring temperature and especially water temperature, since it is waterproof.

Like the DHT22 sensor it is using the One Wire protocol.

A script to test the sensor is supplied in the learning_stuff directory: [waterTemp.py](https://github.com/sensemakersamsterdam/astroplant_explorer/blob/master/learning_stuff/waterTemp.py)


In the Maxim library you can specify things like resolution...

More info how to use the DS18B20 sensor with a Raspberry Pi can be found on [http://domoticx.com/raspberry-pi-temperatuur-sensor-ds18b20-uitlezen/](http://domoticx.com/raspberry-pi-temperatuur-sensor-ds18b20-uitlezen/) (in Dutch)

## BH1750
The BH1750 sensor should be connected to I2C (I2C0, I2C1 or I2C2 does not matter).
Since the BH1750 does not come with a Grove connector we use '4 pin Female Jumper to Grove 4 pin Conversion Cables' Use the standard Grove colour coding: Black=Ground, Red=VCC, White=SDA and Yellow=SCL . 

Since I2C is a 'bus' many sensors can share the same two wires: SDA (data) and SCL (clock).

Make sure different sensors have unique I2C-adresses.

You can see which addresses are in use by the command 'i2cdetect -y 1'

Use the test script "[bh1750.py](https://github.com/sensemakersamsterdam/astroplant_explorer/blob/master/learning_stuff/bh1750.py)"

More information on the I2C protocol can be found at https://learn.adafruit.com/adafruits-raspberry-pi-lesson-4-gpio-setup/configuring-i2c 

More info on the sensor: https://www.raspberrypi-spy.co.uk/2015/03/bh1750fvi-i2c-digital-light-intensity-sensor/ 

## MH-Z19B
The MH-Z19B sensor is a bit different that it uses 5Volt (where all the other sensor work on the standard 3.3V of the Raspberry Pi). Because of this we made a small adapter board with a boost converter.
The converter will boost the 3.3V to 5V. 
You can connect this adapter board with a Grove cable to the UART connector.

![image CO2 adapter board](images/co2_sensor_board.jpg)

The UART protocol uses to wires one from TX (transmit) of the sensor to RX (read) from the Pi, and another from RX of the sensor to TX of the Pi. 

Use the test script "[co2.py](https://github.com/sensemakersamsterdam/astroplant_explorer/blob/master/learning_stuff/co2.py)"

This script needs the pyserial library that is installed on your raspberry. N.B.: if the library 'serial' is installed, please uninstall it.   

More info on the MH-Z19B sensor can be found at https://github.com/UedaTakeyuki/mh-z19 
