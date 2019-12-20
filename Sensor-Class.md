The sensor class is an abstract class (virtual) meaning that it contains the definitions and structure of what a sensor class should look like. Any future inherited class from Sensor that you make should have a definition for the methods and variables that are preceded with the keyword "virtual".

The class is kind of a template for other sensors.

This class is the basis for FlowSensor class and the TempSensorAdafruit class.