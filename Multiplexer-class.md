This is a class that is in charge of communicating with the multiplexer (for the old water system setup with multiplexer and adc: this might change once the new Interlock is in place).

The Multiplexer class has a variable: `std::array<std::pair<int, int>, 4> pins`. This variable has four pairs of ints. Each pair represents a pin number and a status (LOW or HIGH). This status allows the multiplexer to select different channels depending on how you combine the different states.

To initialize a Multiplexer object you can create a default one (meaning no actual information inside of it, just the object) by calling: `Multiplexer object_name;` then you'd have to use the included methods to set the pins of the created `object_name`.

