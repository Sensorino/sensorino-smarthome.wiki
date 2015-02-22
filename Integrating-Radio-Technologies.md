[`base_lib.py`](https://github.com/Sensorino/sensorino-smarthome/blob/master/base_lib.py) in the server's source tree is a python module to make integration of new Radio-Access-Technologies (RATs) with a Sensorino network easy.

The Sensorino server supports any number of Base scripts being connected at the same time, working as gateways to the actual radio module and remote devices.  Only two scripts are currently included in the source tree:
* `base-connect.py` to connect to a Sensorino Base and through it to remote Sensorino nodes..
* `base-dbus-ble.py` to connect to a Bluetooth Low-Energy adapter and remote Bluetooth devices.

One more script `base-test.py` can be used to simulate a Base and a remote node for development.  `base-test.py` and `base-dbus-ble.py` are based on the `base_lib` module.

# base_lib API

A Base script needs to communicate with both the radio adapter in question and the Sensorino Smarthome server.  The Base API helps with the latter.

Three main classes are defined.  See [Sensorino Architecture](https://github.com/Sensorino/Sensorino/wiki/Sensorino-Architecture) in the Sensorino wiki for term definitions.
* `base_lib.base_node` Objects of this class represents one remote node each.

    |Method||
    |---|---|
    |`__init__(addr)`|Constructor, requires the new device's address as a parameter.  The address can be a string or a number.|
    |`get_addr()`||
    |`set_name(name)`||
    |`create_service(...)`|Creates a `base_lib.base_service` object, see further down.  Accepts same parameters as the `base_service` constructor.  The service is added to this `base_node` object.|
    |`add_service(service)`|Adds an existing `base_lib.base_service` object to this node.  Use this for example when subclassing `base_service`.|

* `base_lib.base_service` Objects of this class implement a `base_node`'s services.

    |Method||
    |---|---|
    |`__init__(service_id)`|Constructor, requires the new service's ID.  The ID must be a number, see [Sensorino Architecture](https://github.com/Sensorino/Sensorino/wiki/Sensorino-Architecture) for details.|
    |`get_id()`||
    |`set_name(name)`||
    |`create_channel(...)`|Creates a `base_lib.base_channel` object, see further down.  Accepts same parameters as the `base_channel` constructor.  The channel is added to this `base_service` object.|
    |`add_channel(channel)`|Adds an existing `base_lib.base_channel` object to this service.  Use this for example when subclassing `base_channel`.|
    |`get_values(types)`|Returns list of current values of all service's channels matching any type in `types`, ordered as in the [Sensorino Protocol](https://github.com/Sensorino/Sensorino/wiki/Sensorino-Protocol).  Usually not called by the module user, may be overloaded by user.|
    |`set_values(value_map)`|Called with a `dict` mapping channel IDs (pair of type and channel number within that type) to new values, when new values are to be set, either because this being requested by the server or the user is publishing new values through `publish_values` (see below).  May be overloaded.|
    |`publish_values(value_map)`|Notifies the server that a subset of channels, defined by `value_map` in the same way as in `set_values`, is being updated with new values.  Should only be normally called for _sensor channels_.  Calls `set_values` (see above).|

* `base_lib.base_channel` Objects of this class implement a `base_service`'s channels.

    |Method||
    |---|---|
    |TODO|TODO|

The following functions are also defined: