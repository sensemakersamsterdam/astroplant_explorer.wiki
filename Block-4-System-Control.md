The Astroplant has a central control that schedules measurements, lighting and other actions. 
To get started we make a few modules to learn how to control a Pi.

## Combining the sensor test scripts into one
### read_all.py
Starting from the scripts we used in block 2 to test the individual sensors, we can make a complete script [read_all.py](https://github.com/sensemakersamsterdam/astroplant_explorer/blob/master/block%204/read_all.py) to read all sensors and write the measurements to a file . A loop can do this every x minutes, to produce a nice log.
One way to do this is to concatenate all original test scripts in one large script, but that will make it unreadable. Instead we chose to make the scripts into modules that can be called from a single `read_all.py` script.

To turn the sensor test scripts into modules we:
* copied the scripts from the original directory into a directory Explorer (`/home/pi/Explorer` ).
* removed the loops from the scripts so that they will do one measurement instead of continuous measurements.
* out commented print statements in the scripts, so they will not produce output on import

Then we made the `read_all.py` script that will **try** every sensor: if a sensor is not responding (for example because it got disconnected) the 'try'/'except' statement will return an exception. By handling the exceptions properly, we can prevent the whole script to hang. If we can't get a measurement, we will note 'None' as value. 'None' is an official Python value and recognised by other scripts. So when plotting a line graph, the plotting routines will not complain about 'incorrect' values, just leave a gap in the graph. 'None' is often better than 0, because 0 could be a valid measurement too.

After reading all sensors, we will write the values to a log file. We choose the CSV file format for this.
CSV stands for Comma Separated Value. CSV-files use a comma to seperate the data fields. Instead of a comma, you can use a semi-colon (;) or other delimitator. A CSV file stores tabular data (numbers and text) in plain text. Each line of the file is a data record and each record consists of one or more fields. CSV-files can be opened with either text-editors, such as Notepad or MS Word, or with spreadsheets, such as MS Excel. 

Before we write our measurement data to a file, we check if there is already a file with the given file name: if not we make one and add a header row. If the file exists we append our measurements as a single row. 

Because it is nice to know what is going on, we also show the measurements on the LCD display. For this we first adapt (a copy of) the original `lcdi2c.py` script, so it can be used as a module. In the adapted [lcdi2c.py](https://github.com/sensemakersamsterdam/astroplant_explorer/blob/master/block%204/lcdi2c.py) script we made a 'display' function with 3 arguments: 'text on line 1', 'text on line 2', 'seconds to show the message'.
After a measurement, all individual readings are shown one by one. 
After that, a count down is started until the next measurement.

### alternative: csv_writer.py
The script csv_writer.py also reads the sensors and creates a .csv file. The script csv_writer.py does not read the sensors by itself, but uses 4 other scripts (from block 2) to do this. We will now discuss this script in more detail.

The csv-file record we use has the following fields:

`Datetime (Y-m-d h:m), temperature, co2, light, humidity`

Every time the sensors are read, a new data record (line) is added to the csv-file. Using the datetime we know the exact time of the reading. As we have seen in block 2, the scripts for the sensors have a 'while loop' and continueously read the sensor data. However, for our csv-file one reading is enough. Therefore we have changed the 4 scripts to produce only one reading.


## Starting a Python script automatically
The Raspberry Pi's operating system Raspbian enables us to add extra processes to the start up schedule. We can do this with the functions crontab or systemd. 

### Crontab

Crontab is short for cron table and is a time based job-scheduler, but it can also run scripts at boot. However,  with crontab we are not able to schedule the order of the processes, we can only start it at boot.  Cron is very easy to use. We can open it by typing 

`$ crontab -e`

The general usage of cron is described in the table below:

<pre>
# ┌───────────── minute (0 - 59)
# │ ┌───────────── hour (0 - 23)
# │ │ ┌───────────── day of the month (1 - 31)
# │ │ │ ┌───────────── month (1 - 12)
# │ │ │ │ ┌───────────── day of the week (0 - 6) (Sunday to Saturday;
# │ │ │ │ │                                   7 is also Sunday on some systems)
# │ │ │ │ │
# │ │ │ │ │
# * * * * * command to execute
</pre>

However, since we want to run our script at boot we use the command "@reboot". We add a line at the bottom with the following structure:

`$ @reboot python3 /home/your/path/yourfile.py`

### Systemd
Systemd is somewhat more recent than crontab. With systemd we have control over the order of the processes. If we want to run a python file at boot we have to create two files: the python file AND a service file that runs the python file. 

Two good resources on systemd can be found on the [raspberry pi website](https://www.raspberrypi.org/documentation/linux/usage/systemd.md) and in [this blog post](https://www.raspberrypi-spy.co.uk/2015/10/how-to-autorun-a-python-script-on-boot-using-systemd/)

We added an example of a service file [read_all.service](https://github.com/sensemakersamsterdam/astroplant_explorer/blob/master/block%204/read_all.service), which you can copy to `/lib/systemd/system/`

To start:
 
`sudo systemctl start read_all.service`

To stop: 

`sudo systemctl stop read_all.service`

To check: 

`sudo systemctl status read_all.service`

If everything works fine you can configure your service to start automatically on reboot with: 

`sudo systemctl enable read_all.service`

## Actuator control

A script actuator_control.py controls the LEDs and fans of the AstroPlant Explorer. In this basic version the timing of the LEDs is still hardcoded. Every minute the script evaluates if the light settings have to be changed. (Fans are always on)

The alternative script actuator_control2.py does the same, but uses a 'light recipe' in json format.
In future it is possible to adapt this to read an external file, so we can specify lighting conditions without changing the python code.

To start up automatically a service file could be made, similar to that for read_all.py


## WiFi
Since most of the Astroplant Explorers will run headless (that is without monitor and keyboard) it might be hard to know what is going on.

### Connected to a known network
If the AstroPlant is connected to a known network, it would be nice to show its IP address at start-up. To do this, you can use the script showIP.py. This script should be started automatically at boot in the background.
(with cron or systemd) 

(update: code to read the IP address has been added to read_all.py It now will show the IP address during the first 10 seconds after start-up)

We can use 'SSH' or Secure Shell to make a connection to the Raspberry from another computer, for example your laptop. With SSH you can send commands to your Raspberry, for example to read sensors. Normally we use a SSH-client such as PuTTy to connect to the RPi. VNC is also a great way to control your Pi remotely, but be aware that a Pi Zero might be pretty slow on that.

### No known network: RaspiWiFi
The official AstroPlant is using [RaspiWiFi](https://github.com/jasbur/RaspiWiFi) software to make it easy to connect to your AstroPlant even if it is in a new environment and has no credentials for the local network. With a push on a button, the Pi will set up its own access point (with a SSID name like "AstroPlant AP" ) to which you can connect. When connected you can use any webbrowser to go to a webpage (on 10.0.0.1) , choose the name of the local network from a list, type in the Passkey, and restart the Pi which will show up nicely on the local network.

### Alternative background control for safe shutdown

In the 'official' AstroPlant a background script (adapted from RaspiWiFi) will listen to the state of buttons 2 and 3. If button 3 is pressed lang enough, the Astroplant will either reboot to Access Point mode, if button 2 is pressed lang enough, the Astroplant will shutdown safely. Notice a considerable delay might occur. 

Script shutdown_button.py will shutdown the RPi when pressed button 3 is pressed down for 5 seconds. 
Using crontab, this script could also be started at boot and will run in the background.

# Exercises

<b>Exercise</b>: open script waterTemp_1x.py (block 4) and compare it with waterTemp.py (block2). What is different? 

We can use crontab to schedule this script. Crontab uses the time of the Raspberry Pi to start a certain script. Cron uses the following structure:

`$ m h dom mon dow command path/file

Here 'm' stands for minute, 'h' for hour, 'dom' for day-of-month, 'mon' for month, 'dow' for day of week. In the example below a script is called every monday at 5 am:

`$ 0 5 * * 1 python3 /home/pi/Desktop/script.py  

In the example below a script is read every thirty minutes:

`$ */30 * * * * python3 /home/pi/Desktop/script.py

In the last example the script is read at 6 AM and 18 PM:

`$ * 6,18 * * * python3 /home/pi/Desktop/script.py


<b>Exercise</b>: Open the csv_writer.py file with an editor to check the code. Make sure the path of the 4 scripts to read the sensors is right. Then open crontab and set the csv_writer.py file to be read every 5 minutes.
