Raspberry Pi OS since Bookworm has a more complicated setup. It works on Raspberry Pi 4 or later. If you are doing any development it would be a good idea to start with this version.

You cannot use Pip on Bookworm. Instead we use a virtual environment for Python and install libraries in there without risking breaking the OS managed Python. You are also less likely to break everything when you upgrade the OS.

## Set up the virtual environment
This sets up the virtual environment and loads up the required library modules. requirements.txt is just for convenience and has all the names of the required libraries.
```
cd ~/kangaeru
python3 -m venv -venv
source .venv/bin/activate
python3 -m pip install requirements.txt
```
In this instance we want to run the kangaeru GUI into a real can bus.

Every time that you want to run, first source the environment, then start the kangaeru GUI.
```
cd ~/kangaeru
source .venv/bin/activate
python3 kangaeru_gui.py 222 can0
