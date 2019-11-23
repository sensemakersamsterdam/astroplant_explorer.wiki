The Astroplant has a central control that schedules measurements, lighting and other actions. 

To get started we make a few modules to learn how to control a Pi.

## StartUp

At startup a lot is happening, but especially if your Astroplant is running headless (without a monitor) it is hard to tell what is going on. When you want to log in remotely, you need to know if the Astroplant is connected and what IP address it is assigned to. 

After we start up the Raspberry Pi, several processes will start. These processes are scheduled by the manufacturer. Examples of these processes are: starting up the Operating System (OS), connecting with other hardware (such as the monitor) and connecting to a network (if available).

### Systemd vs Crontab
The Raspberry Pi's operating system Raspbian enables us to add extra processes to the start up schedule. We can do this with the functions crontab or systemd. Here we will discuss shortly the differences between these two.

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

Systemd is more advanced than crontab. However, it is also harder to learn. With systemd we have control over the order of the processes. If we want to run a python file at boot we have to create two files: the python file AND a service file that runs the python file. 

Two good resources on systemd can be found on the [raspberry pi website](https://www.raspberrypi.org/documentation/linux/usage/systemd.md) and in [this blog post](https://www.raspberrypi-spy.co.uk/2015/10/how-to-autorun-a-python-script-on-boot-using-systemd/)


### Connected to a known network
If the AstroPlant is connected to a known network, it shows the IP address. To do this, it uses the script showIP.py. This script will run at boot in the background.

We can use 'SSH' or Secure Shell to make a connection to the Raspberry from another computer, for example your laptop. With SSH you can send commands to your raspberry, for example to read sensors. Normally we use a SSH-client such as PuTTy to connect to the RPi.

### No known network TO DO
If the AstroPlant can not find an known network, it will set up an access point (with a name like AstroPlantAP + unique number) where you need to connect to and the IP address you can log in to (10.0.0.1 or so).

## Back ground control

A background script will listen to the state of buttons 2 and 3. If one of these is pressed lang enough, the Astroplant will either reboot or shutdown. (A message in the LCD display should tell the state (going down... rebooting...))

Script shutdown_button.py will shutdown the RPi when pressed button 3 is pressed down for 5 seconds. 
Using crontab, this script can be started at boot and will run in the background.

## Sensor reading

At regular intervals all sensors will get read and values stored in a file. In block 5 we will send these files to the cloud.

The script csv_writer.py reads the sensors and creates a .csv file. Using crontab we can schedule the script at regular intervals, for example every 5 minutes. The script csv_writer.py does not read the sensors by itself, but uses 4 other scripts (from block 2) to do this. We will now discuss this script in more detail. 

CSV stands for Comma Separated Value. Csv-files use a comma to seperate the data fields. Instead of a comma, you can use a semi-colon (;) or other delimitator t. A CSV file stores tabular data (numbers and text) in plain text. Each line of the file is a data record and each record consists of one or more fields. Csv-files can be opened with either text-editors, such as Notepad or MS Word, or with spreadsheets, such as excel.

The csv-file record we use has the following fields:
> Datetime (Y-m-d h:m), temperature, co2, light, humidity

Every time the sensors are read, a new data record (line) is added to the csv-file. Using the datetime we know the exact time of the reading. As we have seen in block 2, the scripts for the sensors have a 'while loop' and continueously read the sensor data. However, for our csv-file one reading is enough. Therefore we have changed the 4 scripts to produce only one reading. 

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

## Actuator control

We will use a cron job to control the LED lights and fans of the explorer. I the future this might be changed into an interface at the back-end (where you can define 'grow light recipes')