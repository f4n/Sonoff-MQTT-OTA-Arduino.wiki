# Welcome to the Sonoff-MQTT-OTA-Arduino extended wiki. 

This wiki should be an addition to the original project wiki by [arendst](https://github.com/arendst/Sonoff-MQTT-OTA-Arduino/wiki).

## Extensions to the original firmware
* Webserver authentication
* Replacer {mac} in Hostname, MqttClient and MqttTopic
* Added replacer {topic} for Hostname
* Auto detection of external sensors

## External I2C sensors
To use I2C sensors (currently the BMP/BME pressure sensors) on the external sensor connector you have to connect GPIO4 to Ring 1 of the connector. To do this you have to solder a 0Ω resistor between two solder pads, a solder bridge will work as well.

[<img alt="Enable GPIO4 (I2C)" src="https://raw.githubusercontent.com/f4n/Sonoff-MQTT-OTA-Arduino/master/media/EnableI2C.jpg" height="200" />](https://raw.githubusercontent.com/f4n/Sonoff-MQTT-OTA-Arduino/master/media/EnableI2C.jpg)

Thank you [Thinkerman](http://tinkerman.cat/sonoff-th10-th16-sensors-displays-actuators/) for the inspiration.

## External sensor connector (BMP/BME/BH1750 sensor)
The following picture will show how to connect a BME270 to the external sensor port. SLEEVE is the 3V3 power pin, RING2 GND, RING1 GPIO4 (if connected as described before) and the TIP GPIO14.

[<img alt="External sensor connector, BME270" src="https://raw.githubusercontent.com/f4n/Sonoff-MQTT-OTA-Arduino/master/media/ExternalConnector.jpg" height="200" />](https://raw.githubusercontent.com/f4n/Sonoff-MQTT-OTA-Arduino/master/media/ExternalConnector.jpg)

For I2C Devices (like the BME280 or the BH1750) TIP (GPIO14) is connected to SCL and RING2 (GPIO4) to SDA.
