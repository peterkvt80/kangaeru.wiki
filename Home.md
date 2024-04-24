Welcome to the Kangaeru wiki!

Kangaeru demonstrates how to implement J1939 CAN bus ECUs using a Sense Hat and a Raspberry Pi. 

There are three ECUs.

1. An ECU that handles general purpose outputs.
2. An ECU that handles sensor information.
3. A test ECU that runs a GUI specifically for testing these ECUs.

![Kangaeru GUI](https://github.com/peterkvt80/kangaeru/blob/main/kangaeru.png)

Initially these ECUs can run on a virtual CAN bus on the same Raspberry Pi. They can also be run on a real CAN bus if you have the right adapters.