To get data together from several Astroplants throughout the world and to analyse these, we use a central Cloud platform at SURF. Here all data is stored and ready to visualise or analyse. All information can be found at the Sensemakers Github under [sensemakers-iot-platform](https://github.com/sensemakersamsterdam/sensemakers-iot-platform).

## Sending the data
To send the data we use a protocol called MQTT. MQTT or Message Queue Telemetry Transport is a publish-subscribe protocol widely used in the Internet of Things. With this protocol we can send the sensor data to the SURF cloud platform. 

The specific MQTT python module we use is paho-mqtt which you can install with 'pip3 install paho-mqtt'. 
The example script '[read_and_send_all.py](https://github.com/sensemakersamsterdam/astroplant_explorer/tree/master/learning_stuff/by_process/read_and_send_all.py)' shows how to set up a connection and how to send data to it. Note that you have to specify a mqtt host, user and password in a separate file (credentials.py). 

To make sure your data will be labeled as yours: you need to specify it as part of the 'topic' and as 'device_id'.
In case of the example it is 'YourNameHere', which you of course have to replace with your own name.
(note it occurs twice in the code). 

In the back-end the data will be processed automatically into an influx database

(Detailed documentation about pho mqtt can be found on [https://www.eclipse.org/paho/clients/python/](https://www.eclipse.org/paho/clients/python/) )

## Visualising the data



## Analysing the data
...

## Publishing data
...