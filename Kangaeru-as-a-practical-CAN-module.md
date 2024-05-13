In this exercise we will run the GPO and sensor ECUs on a single Raspberry Pi machine and connect them with a real CAN bus. The ECU should start automatically so it will set up the CAN port and run the code. For convenience this uses the legacy version of the OS on an older Raspberry Pi before Bookworm. The latest OS can also be used but you will need to use a virtual environment for Python and that is not so simple.

You will need a couple of suitable CAN adaptors such as the industry standard Peak CAN. My choice is the cheaper Innomaker USB2CAN-cable. You could also use a CAN Hat if you want a tidier solution.

The first thing to do is to install Kangaeru. Follow the instructions in the README for the Buster version of Raspberry Pi OS. 

The CAN port needs the CAN module loaded, the port configured and then brought UP.



Auto starting the ECUs. Unfortunately, the Python modules need to installed as root because they will be run by root. 

[link to how to set up the CAN port automatically]

Adding serial IDs for production systems.