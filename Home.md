Welcome to the Kangaeru wiki!

Kangaeru demonstrates how to implement J1939 CAN bus ECUs using a Sense Hat and a Raspberry Pi. 

There are three ECUs.

1. An ECU that handles general purpose outputs. These would be to operate things like valves, solenoids and lights.
2. An ECU that handles sensor information. I have selected a few functions from the Sense Hat. The Yaw rate is the rate of turning in degrees per second around the Z axis. It uses six axes so that it is always relative to gravity, not the Sense Hat. This might be used to modulate a sprayer boom's outputs so that it sprays less on the inside of a turn and more on the outside. Or raise an alarm if you are turning the tractor too fast and your trailer will become unstable, or your plane is in a flat spin.
3. A test ECU that runs a GUI specifically for testing these ECUs. The GUI has buttons to toggle the general purpose outputs. It also shows sensor information.

![Kangaeru GUI](https://github.com/peterkvt80/kangaeru/blob/main/kangaeru.png)

Initially these ECUs can run on a virtual CAN bus on the same Raspberry Pi for convenience. They can also be run on a real CAN bus if you have the right adapters.