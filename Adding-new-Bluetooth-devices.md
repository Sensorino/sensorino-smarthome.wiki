Communication with Bluetooth Low-Energy devices is currently done through the [`base-ble-dbus.py`](https://github.com/Sensorino/sensorino-smarthome/blob/master/base-ble-dbus.py) Base script and uses Bluez's D-Bus interface which is very new and experimental at the time of writing.

Since very few profiles have been standardized within the GATT Bluetooth profile (used by Low-Energy devices), most manufacturers use ad-hoc profiles causing the need for a special handler for each single Bluetooth Low-Energy devices on the _client side_ (Bluetooth client side, i.e. in the base script in our case).

These handlers / drivers are towards the bottom of the `base-dbus-ble.py` script.  Only the following devices are currently supported:

* [Texas Instruments _SensorTag_](http://processors.wiki.ti.com/index.php/Simplelink_SensorTag),
* _Yeelight Blue_ RGB smart lightbulb.

Since the D-Bus interface is experimental and not fully implemented in Bluez at this time, a second base script, perhaps based on the _gatttool_-based python bindings, may be implemented.  The device handlers should stay the same so in that case they'll probably be moved to a file of their one in the server's source tree.

The script's internal API is made so that adding new device handlers should be very easy.  One class must be created to support a GATT _Characteristic_ and it must be added to the `char_classes` list in the file.  The class's `uuid` member causes the script to trigger the class instantiation when a characteristic of given UUID is found.  The class should use the [[base_lib API|Integrating Radio Technologies]] to translate the characteristic to a Sensorino data channel.

GATT Services map to Sensorino services and GATT Devices map to Sensorino nodes.