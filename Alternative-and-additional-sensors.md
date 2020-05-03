Apart form a learning tool, the Explorer kit is also intended to experiment with different sensors. Especially when the (relative) cheap standard sensors are not performing well, it would be good to experiment with alternatives.  When additional measurements are required, the explorer board can also be a nice base for development.

### Air
The most common things to measure at air in a greenhouse are air temperature, relative humidity and CO2

**DHT22 versus BME280** : since we already found that the DHT sensors are not always performing well, we look into the alternative BME280. This sensor is also very popular and does not cost much more. In the 'official astroplant' software it is already supported. (but the sensor is not standard with Astroplant Maker kits). The idea is to compare both type of sensors some time side by side and discuss the results.

**MH Z19B versus SE-11** : people who have been working with CO2 sensors for a long time have expressed doubts about the use of the cheap MH Z19B sensor for this purpose. A 'relative' affordable alternative seems to be the SenseAir Sunrise SE-11. Again we will do a comparison to see what 'makes sense for this application'

### Light
Most light sensors (like the ‘standard’ BH1750) are intended to measure what the human eye is sensible to, but that is not the same as what plants use for photosynthesis. Instead of Lux and Lumen, growers measure PAR or PPFD.
There are special meters for this, but most are expensive (around 3000 Euro) so the question is: “what do we need to measure for our experiments?” and “can we find affordable sensors to do so”. When characteristics of the light is known, it is possible to find a relation between Lux and PPFD, but if not, measurements can be pretty meaningless.

More background on lighting metrics can be found in [”About PAR, PPF and PPFD, understanding the Metrics”](https://fluence.science/science-articles/horticulture-lighting-metrics/) and [“bepalen of een plant voldoende licht krijgt met een lichtmeter” (in Dutch)](https://www.foodplanting.com/2018/10/22/licht-en-planten-bepalen-of-een-plant-voldoende-licht-krijgt-met-een-lichtmeter/)

The BH1750 is the standard sensor in the Astroplant kits. It is affordable en versatile, but we have to experiment to see how usable its measurements are.

The TSL 2561 is also a much used sensor, with an additional possibility to measure visible and near infra red light apart. 

The SI 1145 is also called a sunlight sensor with a special function to estimate the UV index.

One idea to measure or estimate the light characteristic is by use of a spectrometer. Most spectrometers are expensive too, but we found this [compact AS7265x](https://www.tindie.com/products/onehorse/compact-as7265x-spectrometer/). The same sensor set is also used in [this Horticulture quick start guide](https://nl.mouser.com/pdfDocs/AS7265x_QG000122_1-00.pdf)

We also have a [uFire PAR sensor](https://www.ufire.co/par/) to compare with the BF1750 under different light conditions.

### Water

To estimate the concentration of nutrients in a hydroponic system, eC and pH are often measured. The water temperature is then needed for temperature compensation. Water level can be practical to prevent the system running dry.

We have a [uFire pH sensor](https://www.ufire.co/ph/) to start experimenting with. It is relative affordable and has standard software libraries for both Raspberry Pi (Python) and Arduino.

We also have a [uFire conductivity sensor](https://www.ufire.co/ec/) to experiment. Also here software is available from the manufacturer. 

A waterproof version of the DS18B20 is included with every Astroplant kit and actually doing pretty well. So far there is no reason to look for alternatives. The uFire pH and eC sensors come with a similar sensor for temperature compensation.

Measurement of water level can be practical to prevent plants and pumps running dry. Since water will evaporate a regular check (or timely alert) can be useful. There are many methods to measure water level. In a first experiment a [Milone eTape sensor](https://milonetech.com/products/standard-etape-assembly) was used.


