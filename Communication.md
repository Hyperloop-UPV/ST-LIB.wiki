In this section the usage of all communication related features will be explained.
# PacketValue
PacketValue is a class with the aim of encapsulating the conversion procedure of a value such that is ready to be sent.
It works the following way:

![PacketValue](https://user-images.githubusercontent.com/24866863/204168308-f5802244-b934-4647-9f98-541e05cf41e2.png)

Where:

-The cast_type is the type that needs to be transmitted or the value received from a sender.

-The source is a double pointer thats used to store the reference of the lvalue that will store the data sent or received

-The factor is a number that will multiply the rvalue contained in the source before casting it to the cast_type, this is used to maintain precision in floating point numbers while mainting the bit rate required to transmit the data at minimum. Similary when a new value is stored it is also divided by the factor

