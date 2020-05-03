### Web interface

Since the display of the kit is small (16x2 characters) and we have only 3 physical buttons, it would be interesting to find another way to interact with the kit. Adding a large display and many buttons would make it a lot larger and more expensive. Very often we see now that a web interface is a really good addition. A URL (represented as a QR-code?) would allow users to use their mobile phone to go quickly to overview and configuration pages.

### Use Cases
1. To get a quick overview on the status of the astroplant: a simple dashboard with latest sensor readings, actuator status,  plus a list of the last error messages. For much more detailed info there is the back-end with collected data, so we will not duplicate that. For system and software exceptions, there are local logfiles: A button to download local logfiles on the overview page would also be handy.

2. To configure the wifi network. Like in RaspiWiFi one should be able to select a SSID and give a password when the astroplant is moved to a place where the credentials are different. (In addition, a way to turn the Pi into a Access Point will be needed, otherwise such a web interface won't be useful...)


3. A page for manual entry of measurements not be done by sensors (like measuring plant size) or events that are good to know when interpreting the data. (Liters water added, relocated plant to another room...) Could be simple form with topic(from list), subtopic (from list) and message (free text field) to send over MQTT 

4. Maybe a page to start and stop AE processes: List with row buttons on/off.

5. A page to start and stop the making of a time lapse video. (Preview, start/stop button, interval, number of images taken so far. )

### Links 
Flask is a candidate to make a web interface. It is light weight Python based and runs on a Pi.

* A basic intro about Flask on the Raspberry Pi can be found at [Pi Projects](https://projects.raspberrypi.org/en/projects/python-web-server-with-flask)

* A much more elaborate source [Explore Flask](https://exploreflask.com/en/latest/)

* There is also the official [user guide](https://flask.palletsprojects.com/en/1.1.x/#user-s-guide) and [tutorial](https://flask.palletsprojects.com/en/1.1.x/tutorial/) 

* Maybe [Flask-mqtt](https://flask-mqtt.readthedocs.io/en/latest/) is also interesting to look at.