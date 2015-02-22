[`base_lib.py`](https://github.com/Sensorino/sensorino-smarthome/blob/master/base_lib.py) in the source tree is a python module to make integration of new Radio-Access-Technologies (RATs) with Sensorino networks easy.

The Sensorino server allows any number of Base scripts being connected to it at the same time, working as gateways to the actual radio modules and, through them, to remote devices.  Only two scripts are currently included in the source tree:
* `base-connect.py` to connect to a Sensorino Base and through it to remote Sensorino nodes..
* `base-ble-dbus.py` to connect to a Bluetooth Low-Energy adapter and remote Bluetooth devices.

One more script `base-test.py` can be used to simulate a Base and a remote node for development.  `base-test.py` and `base-ble-dbus.py` are based on the `base_lib` module.

A Base script needs to communicate with both the radio adapter in question and the Sensorino Smarthome server.  The Base API helps with the latter task.

# base_lib Example

This creates a very simple network with one remote node, one service and two data channels: one sensor and one actuator.  See [`base-test.py`](https://github.com/Sensorino/sensorino-smarthome/blob/master/base-test.py) and [`base-ble-dbus.py`](https://github.com/Sensorino/sensorino-smarthome/blob/master/base-ble-dbus.py) for more elaborate examples.

```python
import base_lib

node_addr = 10
service_id = 5

node = base_lib.base_create_node(node_addr)
service = node.create_service(service_id)
actuator_channel = service.create_channel('switch', True)
sensor_channel = service.create_channel('temperature', False)

# Run until interrupted or server boots us
base_lib.base_init('example-name')
while True:
    try:
        base_lib.base_run(60)
    except KeyboardInterrupt:
        break
    except base_lib.BaseDisconnect:
        break
base_lib.base_done()
```

# base_lib API

Three main classes are defined.  See [Sensorino Architecture](https://github.com/Sensorino/Sensorino/wiki/Sensorino-Architecture) in the Sensorino wiki for term definitions.
* `base_lib.base_node` Objects of this class represent one remote node each.  There's generally no point in subclassing `base_node`.

    |Method||
    |---|---|
    |`__init__(addr)`|Constructor, requires the new device's address as a parameter.  The address can be a string or a number.|
    |`get_addr()`||
    |`set_name(name)`||
    |`create_service(...)`|Creates a `base_lib.base_service` object, see further down.  Accepts same parameters as the `base_service` constructor.  The service is added to this `base_node` object.|
    |`add_service(service)`|Adds an existing `base_lib.base_service` object to this node.  Use this for example when subclassing `base_service`.|

* `base_lib.base_service` Objects of this class implement a `base_node`'s services.  You may use objects of `base_service` as is or subclass it.

    |Method||
    |---|---|
    |`__init__(service_id)`|Constructor, requires the new service's ID.  The ID must be a number, see [Sensorino Architecture](https://github.com/Sensorino/Sensorino/wiki/Sensorino-Architecture) for details.|
    |`get_id()`||
    |`set_name(name)`||
    |`create_channel(...)`|Creates a `base_lib.base_channel` object, see documentation further down.  Accepts same parameters as the `base_channel` constructor.  The channel is added to this `base_service` object.|
    |`add_channel(channel)`|Adds an existing `base_lib.base_channel` object to this service.  Use this for example when subclassing `base_channel`.|
    |`get_values(types)`|Returns list of current values of this service's channels matching any type in `types`, ordered as in the [Sensorino Protocol](https://github.com/Sensorino/Sensorino/wiki/Sensorino-Protocol).  Not usually called by the module user, may be overloaded by user.|
    |`set_values(value_map)`|Called with a `dict` mapping channel IDs (pair of type and channel number within that type) to new values, when new values are to be set, either because this is being requested by the server (for actuator channels) or the user is publishing new values of sensor channels through `publish_values` (see below).  May be overloaded.|
    |`publish_values(value_map)`|Notifies the server that a subset of channels, defined by `value_map` in the same way as in `set_values`, is being updated with new values.  Should only be normally called for _sensor channels_.  Calls `set_values` (see above).|

* `base_lib.base_channel` Objects of this class implement a `base_service`'s channels.  The module user will normally want to subclass `base_channel` for actuators in order to handle the server's `.set_value` calls.

    |Method||
    |---|---|
    |`__init__(type, writable, init_val=None)`|Creates a `base_lib.base_channel` object.  `type` is the new channel's physical data type (implies measurement unit of the values published and accepted from server).  `writable` should be true for actuator channels, false otherwise.  `init_val` is the optional initial value for the channel.|
    |`get_type()`||
    |`get_chan_num(service)`|Accepts a `base_lib.base_service` parameter and returns the channel number of this channel within the service.  Together the channel data type and channel number form the channel ID, unique within the service.  If channel is not part of the service, an exception will be raised.|
    |`is_actuator()`|True if `__init__`'s `writable` argument was True.|
    |`set_name()`||
    |`get_value()`|Returns channel's current value -- this may be the last value published (for sensors) or set (for actuators) or, if overloaded, it may trigger reading the value at the time of the call from a remote device.|
    |`set_value(new_value)`|Sets a new value for this channel.  User code is not expect to use this method, but may overload it to implement actuator channels.  Server will call this when it requests a new actuator value to be set and `.publish_value` (see below) will call this for sensor channels.
    |`publish_value(new_value)`|Updates the channel's value and sends the new value to the server.  Should normally only be called for sensor channels.|

The following functions are also defined:

|Function||
|---|---|
|`base_lib.base_create_node(...)`|Creates a new `base_lib.base_node` object (same as if the constructor was called) and adds it to the base_lib's state making it visible to the server.|
|`base_lib.base_add_node(node)`|Adds an existing `base_node` object to base_lib's state.|

Main loop functions:

|Function||
|---|---|
|`base_lib.base_init(base_name)`|Connects this base script to the server and introduces ourselves as `base_name`.  The name should be a unique local radio adapter's name or identifier so that the server knows which radio adapter to use for traffic addressed to a node which has been detect through this base script instance.|
|`base_lib.base_run(timeout)`|Run the server communication main loop for `timeout` seconds.  It is possible to integrate this main loop with other python main loops based on `select` calls.|
|`base_lib.base_done()`|Call this to close the server connection and free up any resources.|