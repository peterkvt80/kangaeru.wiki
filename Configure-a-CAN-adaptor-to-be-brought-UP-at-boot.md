CAN adaptors usually need a few lines of code to be typed in before they run. It is inconvenient to do this every time. Follow these steps to get a CAN bus going automatically.

To install the CAN modules edit this 
```
sudo nano /etc/modules-load.d/can.conf
```
and insert these two lines
```
can
can_raw
```
To configure the CAN port and bring it up
```
sudo nano /etc/systemd/network/80-can.network 
```
and insert this block of code
```
[Match]
Name=can0

[CAN]
BitRate=250K
FDMode=False
RestartSec=100ms
```
Type this line to install the startup code, and every time that you change 80-can.network file
```
sudo systemctl restart systemd-networkd
```
To install the code so that it always runs at start up type
```
sudo systemctl enable systemd-networkd
```
You can now reboot or type the follow line to activate the CAN bus. If
To check that the CAN bus is available
``
ip a
```
It should include CAN0 bus with the status as UP. If it isn't then check everything, especially the case. for example, if you have a small k the CAN bus will not be usable.
```
# bad
BitRate=250k
# good
BitRate=250K
```