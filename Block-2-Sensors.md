The Explorer kit uses the same basic sensors as the 'real' Astroplant. We also use the exact same software libraries to be as compatible as possible. Off course the Explorer is meant to experiment so there is plenty of room to add different sensors (to compare them with the standard ones or investigate other aspects.)
Standard are:
* DHT22 for air temperature and humidity
* DS18B20 for water temperature
* BH 1750 for light intensity
* MH-Z19B for CO2

Software installation is described at [the Astroplant Gitbook pages](https://astroplant.gitbook.io/join-mission/astroplant-software/building-your-software-from-scratch) under **step 7: Test sensors**

## DHT22
The DHT22 sensor should be connected to D17.

It uses the One Wire protocol which has to be enabled in the Rasp-config. More info...

Use the test script "AdafruitDHT.py 2302 17" from the directory "Adafruit_Python_DHT/examples "

Be sure to specify pin 17 in scripts you test with.

## DS18B20
The DS18B20 sensor should be connected to D4.

Like the DHT22 sensor it is using the One Wire protocol. (same stuff applies...)

Use the test script "waterTemp.py" from the directory "sensor-test-scripts"

In the Maxim library you can specify things like resolution...

More info how to use the DS18B20 sensor with a Raspberry Pi can be found on [http://domoticx.com/raspberry-pi-temperatuur-sensor-ds18b20-uitlezen/](http://domoticx.com/raspberry-pi-temperatuur-sensor-ds18b20-uitlezen/) (in Dutch)

## BH1750
The BH1750 sensor should be connected to I2C (I2C0, I2C1 or I2C2 does not matter).

Since I2C is a 'bus' many sensors can share the same two wires: SDA (data) and SCL (clock).

Make sure different sensors have unique I2C-adresses.

You can see which addresses are in use by the command 'i2cdetect -y 1'

Use the test script "bh1750.py" from the directory "sensor-test-scripts"

More information on the I2C protocol can be found here...

## MH-Z19B
The MH-Z19B sensor is a bit different that it uses 5Volt (where all the other sensor work on the standard 3.3V of the Raspberry Pi). Fortunately there are a couple of 5V pins on the GPIO which you can use.
We advise not to use the Grove connectors here but 4 Dupont jumper wires to 5V, GND, TX (14) and RX (15).

The UART protocol uses to wires one from TX (transmit) of the sensor to RX (read) from the Pi, and another from RX of the sensor to TX of the Pi. 

Use the test script "co2.py" from the directory "sensor-test-scripts"

More information on the UART protocol can be found here...

More info on the MH-Z19B sensor can be found here...
