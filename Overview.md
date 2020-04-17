Back to [Phase 2: improvements & extensions - New Software](https://github.com/sensemakersamsterdam/astroplant_explorer/wiki/Phase-2:-improvements-&-extensions)

In theory the Astroplan Explorer boards could run the full Astroplant Explorer software.  Perhaps with some adaptation.  However, this full stack is aimed at controlling a 'production' Astroplant Explorer.  There is lots of code usefull for maintenance and running the machine in an experiment.  But this obfuscates the essential code and makes it less suitable for learning and experimentation.

Hence a new stack is under development, specifically for the **Astroplant Explorer boards**.  It ams to provide:
* a framework that can be used over and over, that allows you to concentrate on setting up your experiment, and not to waste time on all kinds of device idiosyncrasies. Unless you like the low level fiddling with bits and bytes. Then you are welcome to contribute to the libraries.
* a library with driver sub-programs for all the sensors on the board as well as for newly proposed sensor types.
* lots of demo's to help you figuring out how a device can be used on its own or perhaps interacting with another device.  How programs can communicate, with each other; perhaps on the same RasPi Explorer board or perhaps with other boards in the network. And of course with backends like the Sensemakers' backend at Surf-Sara.

To learn more, continue at [[Concepts and structure]].