Welcome to the m5_sensorhub wiki!

# Wiring and installation
Please follow the guide as written in the _readme.md_ file or visit the following page: [readme website](https://martin-de-boer.github.io/m5_sensorhub/)

The image above is a sketch of how the AtomPoE is connected to a netwerk. For this netwerk we used several components. We connected the AtomPoE with its own components to a PoE injector via an ethernet cable. This PoE injector is via its own ethernet cable connected with the router. This way, a laptop or computer can easily be connected to the router via WiFi. In the next few paragraphs we'll explain in more detail what each component does.

## AtomPoE
The AtomPoE can load an Arduino code to gather information from it's sensors. For this, we used three libraries: the Adafruit_SGP30, M5AtomS3 and M5UnitENV library. The AtomPoE also has a small display where it can display information, like information from the sensor units.

## Mini TVOC/eCO2 Gas Unit


## ENV. III Sensor Unit


## Grove Gas sensor MQ9


## Libraries

### M5AtomS3 Library
The main function of this library is to make coding the atom easier and make the display work without having to code a lot. 

### Adafruit_SGP30 Library
This library is a library meant for use together with the gas and air quality sensor. The library makes it easy to set up the sensor.

### M5UnitENV Library
This library is for use with the M5Unit-ENV-III. This component houses the QMP6988-sensor and SHT30-sensor, and the library makes it easy to set up.
