# New Software

1. [[Overview]]
1. [[Concepts & structure]]
1. Lib
    1. [[Drivers]] is where the drivers for periphereals like Buttons, temperature sensors, LCD displays, relays and all other stuff live.  We need a separate driver for all pieces of equipment. In our application we only are concerned with controlling our experiments.  All low level device specific mumbo-jumbo is hidden in the driver and only of concern when you want to use a new device type.
    1. [[Utilities]] is a collection of tools. Examples are MQTT communication, getting your IP address(es), reading a configuration file. By using this library we need to write and maintain this utility stuff only once, and we create a common way of doing things.
1. Demos
    1. [[Basic]]
    1. [[Advanced]]
        1. [[Show IP address]]
        1. [[Shutdown button]]
    1. [[MQTT demos]]

    1. [[SampleApplication]]