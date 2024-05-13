In this exercise we will run the GPO and sensor ECUs on a single Raspberry Pi machine and connect them with a real CAN bus. The ECU should start automatically so it will set up the CAN port and run the code. For convenience this uses the legacy version of the OS on an older Raspberry Pi before Bookworm. The latest OS can also be used but you will need to use a virtual environment for Python and that is not so simple.

You will need a couple of suitable CAN adaptors such as the industry standard Peak CAN. My choice is the cheaper Innomaker USB2CAN-cable. You could also use a CAN Hat if you want a tidier solution.

## Install Kangaeru
Follow the instructions in the README for the Buster version of Raspberry Pi OS. 
[README.md](README.md)
## Auto start the CAN bus
Follow instructions in this Wiki which shows how to get the CAN adapter automatically loaded and ready on each boot.
[Auto initialise CAN bus](https://github.com/peterkvt80/kangaeru/wiki/Configure-a-CAN-adaptor-to-be-brought-UP-at-boot)
## Install the Python libraries as root
Auto starting the ECUs will be done by root. This means that the Python modules also need to installed as root.
```
$ sudo pip install python-can
$ sudo pip install can-j1939
$ sudo pip install python-time
$ sudo pip install uptime
```
## Get ECUs to run
Use systemd. (rc.local is easier but deprecated).

Create a script by copying [startecus](startecus):
```
sudo cp ~/kangaeru/startecus /etc/init.d
```
then edit it, and change the file path where it says ```peter``` to your own path.
```
sudo nano /etc/init.d/startecus
```
If you are making more than copy of the ECU then you will need to set the serial numbers and startecus is where you can do that. The serial numbers are in the line of code that starts the ECU. For example, the GPO ECU is set to 4321. The serial number is used as part of the Isobus name so any production run needs unique serial numbers.
```
python3 /home/peter/kangaeru/ecu_gpo.py 4321 can0 &
python3 /home/peter/kangaeru/ecu_turn_sense.py 6543 can0 &
```
You should now have an ECU that will communicate over a physical CAN bus. You will need to run the test ECU on another computer and CAN adapter.