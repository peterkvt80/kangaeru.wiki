# Kangaeru wiki
Kangaeru is a set of three demo ECUs that run on a CAN bus using the J1939 protocol.

You need a Raspberry Pi with a Sense Hat running the Buster version of the Raspberry Pi OS. If you want to run the very latest Raspberry Pi OS you will need to create a virtual environment. That will be described later. For now, these are the instructions when using an older OS and using a virtual CAN interface.

[More notes about running using a virtual environment and with a real CAN bus TBA]
## Installation

Do this when setting up the system
```
sudo apt update
sudo apt upgrade
cd ~
git clone https://github.com/peterkvt80/kangaeru.git
cd kangaeru
pip install can-j1939
```
Now start Thonny and click on `Switch to regular mode` and restart Thonny. Go to `Manage packages..`. Search on Pypi and install these packages.
```
can-j1939
python-can
```


Back on the command line, do this before each session
```
sudo modprobe vcan
sudo ip link add dev vcan0 type vcan
```

Now you can run the three ECUs. You can run them all from the command line. While developing the system, it is convenient to run one in Thonny. Load ecu_gpo.py into Thonny and run it. For the other ECUs you can run them from the command line in separate tabs or windows...
```
python3 ecu_turn_sense.py
python3 kangaeru_gui.py
```
# Kangaeru GUI
The buttons toggle the general purpose outputs. The other values come from the Sense Hat ECU.
![Kangaeru GUI](https://github.com/peterkvt80/kangaeru/blob/main/kangaeru.png)