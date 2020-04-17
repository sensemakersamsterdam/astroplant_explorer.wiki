Back to [Phase 2: improvements & extensions - New Software](https://github.com/sensemakersamsterdam/astroplant_explorer/wiki/Phase-2:-improvements-&-extensions)

# Concurrency and MQTT
Controlling something like the Astroplant Explorer board (or the full Astroplant for that matter) means that you need to do multiple things, seemingly at the same time. Example: when your program wants to read a couple of CO2 measurements and then compute the average, you still want to be able to press a button. This means that the processor of your Raspberry needs alternate between these two task quickly, giving you the impression that both happen at the same time.
On a Raspberry Pi with Python as the program language there are multiple ways of doing this:
* **AsyncIO** is a pure python library to implement co-operative multi-tasking. Everything runs in the same Python program, so all variables can be shared. Unfortunately AsyncIO is conceptually quite complicated. Moreover you need to use low-level library stuff to prevent IO from blocking your program. 
* We can use the Python **Threading** library.  This allows to run multiple "threads of execution" at the same time on the CPU cores. This is in the same program. Global variables are shared. But due to the real asynchronous execution, nasty timing bugs can happen. And strict locking protocols need to be followed to prevent this from happening.
* So we have chosen to implement the various tasks that need to be performed as separate processes. Conceptually easy. Totally the same as you are probably used to program: serially one thing at a time.  But separate programs cannot easily share data. They are separate programs!.  So we need a way to share data.  To do this MQTT is used. The reasons:
    * We already will be using MQTT to send data (in the form of messages) to the Sensemakers backend at Surf-Sara.
    * The pub-sub model is good for complicated and adaptive plumbing of components in your application.
    * MQTT always communicates over TCP/IP connections. So the communication partners can be on the same machine (like the AE RasPi, but also on other machines.  Only requirement is that the need a TCP/IP connection. This allows networks of Astroplant Explorers, but also perhaps specific sensors with their own processor like an ESP8266.  Even Arduino's can use MQTT.
    * MQTT is slow compared to other mechanisms, but more than fast enough for our purpose. We currently do no real-time work on the AE.  And if we are going to, we would not use the Pi for this but rather a dedicated co-processor.

