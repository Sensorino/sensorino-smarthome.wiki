This wiki is used for Sensorino documentation specific to the _Sensorino-smarthome_ server.  Refer to [the Sensorino project's main wiki](https://github.com/Sensorino/Sensorino/wiki) for all other information.

## Sensorino Server

This project implements a server for a Sensorino network, the piece that keeps the network together.  Most importantly it provides a nice Graphical User Interface to the network, but it also has other functions.  There is space for minor and major improvements in some areas.

[<img alt="Web UI main screen" src="http://i.imgur.com/BwAsAa0.png" width="24%" />](http://i.imgur.com/BwAsAa0.png)
[<img alt="Web UI statistics screen" src="http://i.imgur.com/NcVQsjk.png" width="24%" />](http://i.imgur.com/NcVQsjk.png)
[<img alt="Web UI widget creator" src="http://i.imgur.com/fGFwaHm.png" width="24%" />](http://i.imgur.com/fGFwaHm.png)
[<img alt="Web UI console screen" src="http://i.imgur.com/ZanUCOD.png" width="24%" />](http://i.imgur.com/ZanUCOD.png)

The following diagram illustrates the general architecture of the server and how it fits in with the rest of the Sensorino software.   <span style="color: cyan">Cyan</span> boxes represent software that is part of the Sensorino project.  <span style="color: white; background: cyan; text-weight: bold">White</span> boxes are for 3rd party opensource software.  <span style="color: violet">Violet</span> boxes are show elements that are planned or work-in-progress (non-functional in any case).

![Sensorino software overview](https://rawgit.com/Sensorino/Sensorino/master/doc/diagram-software.0.svg)

## HOWTO

* [[Quick server setup]] instructions.
* [[Set it up on a tiny Tp-Link TL-WR703n router|TL-WR703n based server]].

See also the [project's README](https://github.com/Sensorino/sensorino-smarthome/blob/master/README.md).

## Documentation

See [the Sensorino project's main wiki](https://github.com/Sensorino/Sensorino/wiki) for other information.  This wiki is for the server-specific documentation.

Documentation work-in-progress.

[[HTTP API]] used by the server's HTML5 GUI and for use by other applications.

[[Base_lib API]] for interfacing with new Radio Access Technologies.

[[Adding new Bluetooth devices]] to the Bluetooth Low-Energy (GATT profile) base script.

## Contact

sensorino@googlegroups.com is the open mailing list for the project. You can also submit specific feedback through the github Issues for each specific subproject.