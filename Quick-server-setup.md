# Demo mode

To really quickly try out the Sensorino Smarthome server without any real hardware try the demo mode in which a script simulates a Sensorino network.

1. Check out the server code: `git clone https://github.com/Sensorino/sensorino-smarthome.git`
1. Run it: `cd sensorino-smarthome; ./server.py &`
1. Run the test base script (the simulator): `./base-test.py &`
1. Point your browser at _http://localhost:8000/_ to load the User Interface.

# Or with actual Sensorino devices

1. Make sure you've set up some remote nodes and one Base node following [[the instructions on Sensorino wiki|https://github.com/Sensorino/Sensorino/wiki#howto]].
1. Decide what machine you want to use as your server, only prerequisite is Linux-capable.  Connect the Base's serial port to that machine through a USB-to-Serial adapter or otherwise.
1. Check out the server code: `git clone https://github.com/Sensorino/sensorino-smarthome.git`
1. Run it: `cd sensorino-smarthome; ./server.py &`
1. Run the base script: `./base-connect.py &`.  It will try some standard serial port device paths but you pass it a parameter to point at a specific port to which the Base is connected.
1. Point your browser at _http://localhost:8000/_ to load the User Interface.  Edit `config.py` to change what interface and port the server is listening on.  _Note_: default is on all interface, consider security.

# Prerequisites: python, git

1. Make sure python 2.7 or later is installed on your system: just run `$ python`, see if it works.  It probably does unless you're using a very specialized Linux distribution such as OpenWrt in which case you'll need to install it.
1. You'll need git to clone the software below, install it if you don't have it.  Do one of the following depending on your distro: `apt-get install git`, `zypper install git`, `emerge git`, `opkg install git`, `pacman -S git`, etc.