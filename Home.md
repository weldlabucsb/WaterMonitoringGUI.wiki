Welcome to the WaterMonitoringGUI wiki!

Here you'll be able to find every information you can about the code.

The idea of this WiKi is to serve a reference for future use.

The new water monitoring GUI has multiple elements all included in this Github. The first one is the Arduino code which has now being revamped. It has been transformed from the functional-based programming to a more object-oriented programming.

For now the classes are all included in the arduino ino file but this will probably change with the course of time, and we will put the new classes in a .cpp and .h files so that we can just import the classes as #import <water_classes.h> (or some similar name). And then the actual Arduino .ino would be extremely simple and short because the hard job is being done by the c++ classes in the external files.

Without further ado, let me introduce the main classes defined in the code: Sensor, Multiplexer, FlowSensor (inherited from Sensor), TempSensorAdafruit (inherited from Sensor), and SerialSensorInterface.

These five classes all do a different thing and facilitate the communication of the Arduino with the PC through serial communication.