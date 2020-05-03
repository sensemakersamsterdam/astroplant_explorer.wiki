Apart form a learning tool, the Explorer kit is also intended to experiment with different sensors. Especially when the (relative) cheap standard sensors are not performing well, it would be good to experiment with alternatives.  Also when additional measurements are required, the explorer board can be used for development.

### Air
The most common things to measure at air in a greenhouse are air temperature, relative humidity and CO2

**DHT22 versus BME280** : since we already found that the DHT sensors are not always performing well, we look into the alternative BME280. This sensor is also very popular and does not cost much more. In the 'official astroplant' software it is already supported. (but the sensor is not standard with Astroplant Maker kits). The idea is to compare both type of sensors some time side by side and discuss the results.

**MH Z19B versus SE-11** : people who have been working with CO2 sensors for a long time have expressed doubts about the use of the cheap MH Z19B sensor for this purpose. A 'relative' affordable alternative seems to be the SenseAir Sunrise SE-11. Again we will do a comparison to see what 'makes sense for this application'

### Light
Most light sensors (like the ‘standard’ BH1750) are intended to measure what the human eye is sensible to, but that is not the same as what plants use for photosynthesis. Instead of Lux and lumen, growers measure PAR or PPFD.
There are special meters, but these are expensive (around 3000 Euro) so the question is: “what do we need to measure for our experiments?” and “can we find affordable sensors to do so”. When characteristics of the light is known, it is possible to find a relation between Lux and PPFD, but if not measurements can be pretty meaningless.

More background on lighting metrics can be found in [”About PAR, PPF and PPFD, understanding the Metrics”](https://fluence.science/science-articles/horticulture-lighting-metrics/) and [“bepalen of een plant voldoende licht krijgt met een lichtmeter” (in Dutch)](https://www.foodplanting.com/2018/10/22/licht-en-planten-bepalen-of-een-plant-voldoende-licht-krijgt-met-een-lichtmeter/)

Looking for an affordable approach...

BH1750

TSL 2561

SI 1145

Spectro meter

[uFire PAR sensor](https://www.ufire.co/par/)

### Water
Temperature...

[uFire pH sensor](https://www.ufire.co/ph/)

[uFire conductivity sensor](https://www.ufire.co/ec/)

water level...


