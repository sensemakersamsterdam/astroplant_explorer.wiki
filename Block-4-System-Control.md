The Astroplant has a central control that schedules measurements, lighting and other actions. 

To get started we make a few modules to learn how to control a Pi.

## StartUp

At startup a lot is happening, but especially if your Astroplant is running headless (without a monitor) it is hard to tell what is going on. When you want to log in remotely, you need to know if the Astroplant is connected and what IP address it is assigned to. 

### Connected to a known network
If the AstroPlant is connected to a known network, it shows the SSID and its IP address. To do this, it uses the script showIP.py. 

If you want to run it at boot, we need a cron job to do that. To start the cronjob, do the following. 
Start a terminal and type:

`$ crontab -e`

This will open the crontab editor. Scroll down and add the following line:

`$ @reboot python3 /home/pi/astroplant_explorer/block4/showIP.py`

Then press "CTRL + x" to exit crontab and click "y" to confirm the change.

If you want to test it, you can reboot by entering: 

`$ sudo reboot now`

After rebooting it will show the IP address and the current time.

### No known network TO DO
If the AstroPlant can not find an known network, it will set up an access point (with a name like AstroPlantAP + unique number) where you need to connect to and the IP address you can log in to (10.0.0.1 or so).

## Back ground control

A background script will listen to the state of buttons 2 and 3. If one of these is pressed lang enough, the Astroplant will either reboot or shutdown. (A message in the LCD display should tell the state (going down... rebooting...))

Script shutdown_button.py will shutdown the RPi when pressed longer than 5 seconds. 
Using crontab, this script can be started at boot and will run in the background.

## Sensor reading

At regular intervals all sensor will get read and values stored in a file (or later send to the back-end). We will use the same software for the Explorer as the official Astroplant.

## Actuator control

We will use a cron job to control the LED lights and fans of the explorer. I the future this might be changed into an interface at the back-end (where you can define 'grow light recipes')