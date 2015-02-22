Tp-Link's TL-WR703n router model is used in many DIY projects because it's tiny in size (5cm x 5cm), cheap ($15-$20) and run Linux well supported by the [OpenWRT Linux distribution](https://openwrt.org/).  It is also quite power-efficient.  It only has 32MB or RAM but is capable of running python and the Sensorino Smarthome server to manage Arduino-based Sensorino nodes.

![A TL-WR703n router disassembled](http://www.cse.dmu.ac.uk/~sexton/ENGD2003/web/openwrt/disassembled_tp_link_tl_wr703n.jpg)

Not extremely fast when running python but well usable.  Not recommended for Sensorino server development where you'd need to restart the python process often.

It has Wi-Fi, ethernet and USB connectivity.  If you want a single server to also service Bluetooth Low-Energy or other Radio Access Technologies you'll need to connect adapaters through USB, or use a more capable router or another machine for the server.

There's some space left in the enclosure for added electronics.

## Steps outline

### Install OpenWRT on the router

Follow instuctions in [relevant OpenWRT wiki page](http://wiki.openwrt.org/toh/tp-link/tl-wr703n), then continue with basic OpenWRT setup.

### Enable _extroot_

The built-in flash is only 4MB in this device.  You'll definitely need to use external storage, such as a tiny USB memory, before installing any further packages from `opkg`.  Follow instuctions in [relevant OpenWRT Extroot wiki page](http://wiki.openwrt.org/doc/howto/extroot) or [one of many tutorials](http://en.code-bude.net/2013/02/16/how-to-increase-storage-on-tp-link-wr703n-with-extroot/) available.

### Install python, git, screen

It should be enough to simply install these two using opkg:
```shell
# opkg update
# opkg install python git screen
```

Python is the only real dependency of the Sensorino Smarthome server.  We'll want git to check out latest source code, and _screen_ for running the server processes in.  You may also want picocom or minicom to watch the serial port traffic directly, during testing, development, etc.

### Connect Base node

There are two options on this device:

* Connect the Base node's serial port directly to the routers serial port.  This requires some soldering skills because there's no serial connector on the outside of the WR703n enclosure but there are pins on it's main board where cables and a socket can be soldered in.  There are many tutorials for this on the web but the pinout is documented on the [OpenWRT wiki page for this router.](http://wiki.openwrt.org/toh/tp-link/tl-wr703n).
    In my experience the hardware serial port wasn't reliable enough to talk to the Arduino.  Every some hundreds of characters a few were lost or corrupt, perhaps due to clock imprecision.  It also seems that placing the basic [nRF24L01+](https://github.com/Sensorino/Sensorino/wiki/nRF24L01) close to the router interferes with the nRF24L01 radio enough to break most communication over it.  Perhaps modules with the non-PCB antenna work better, and can still fit inside the WR703n's enclosure.  Another possibility is to disable the Wi-Fi radio in the router and only use its Ethernet port to connect -- this may be feasible if you're already running another wireless router at home.
* Use a USB connection either with USB-equipped Sensorino (Arduino) boards or with a USB-to-Serial converter ($2 on aliexpress.com) as you normally would to install sketches on your Arduino.  This allows you to easily use a USB extender cable to place the Base node a metre or two away from the router.

If using USB:
* You'll need a USB hub ($4+ on aliexpress.com) to be able to connect both a USB-to-Serial adapter and the USB memory stick for extroot.
* Additional kernel modules are needed to drive the USB-to-Serial adapter, not installed by default on OpenWRT:

    ```shell
# opkg install kmod-usb-serial kmod-usb-serial-cp210x kmod-usb-serial-ftdi kmod-usb-serial-pl2303
```

### Run the server

As in the [[quick server setup]] page:
```shell
# git clone https://github.com/Sensorino/sensorino-smarthome.git
# cd sensorino-smarthome
# ./server.py &
# ./base-connect.py &
```

_Note_: if using OpenWRT's build of bash job control through `bg`, `fg`, etc. is not supported.  It's best to open one GNU `screen` window for `server.py` and one for `base-connect.py` and run them in the foreground.  Eventually you'll want to launch these processes automatically from init scripts of course.

_Note_: `server.py` will take some to start up on this router, wait until it prints its "_Serving..._" line beofre starting `base-connect.py`.  Some swap space is also recommeneded when running python on this router.