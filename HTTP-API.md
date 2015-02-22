The server loads the network addresses from `config.py` and, among other interfaces, starts listening for HTTP requests.  The default is to listen on port 8000 of all available interfaces.  This built-in HTTP server serves static files from the `static/` subdirectory, where the User Interface resources are and also serves a few dynamic API calls that are described below.

All API request and response bodies are [JSON](https://en.wikipedia.org/wiki/JSON) encoded.

Keep-alive is supported.  Streaming endpoints use the [_Chunked_ transfer-encoding](http://en.wikipedia.org/wiki/Chunked_transfer_encoding).

The streaming endpoints don't currently enforce any time limits and there's no per-IP or other limits.  Request timeout, error handling and reconnection guidelines similar to [those of Twitter](https://dev.twitter.com/streaming/overview) are recommended.

The following 6 endpoints exists at this time.

|Endpoint|GET|POST|
|---|---|---|
|`/api/sensorino.json`|Returns current network state tree.  _Time parameters_ optional.| _N/A_ |
|`/api/stream/sensorino.json`|Streams a list object.  First element contains current network state tree (same as `/api/sensorino.json`).  Subsequent elements contain state change events.| _N/A_ |
|`/api/console.json`|Returns the last _N_ lines of Sensorino logs, each consisting of the timestamp and the [Sensorino Protocol](https://github.com/Sensorino/Sensorino/wiki/Sensorino-Protocol) JSON object.  _N_ is 30 right now.  _Time parameters_ optional.|Sends provided [Sensorino Protocol](https://github.com/Sensorino/Sensorino/wiki/Sensorino-Protocol) JSON object to a remote device.|
|`/api/stream/console.json`|Streams a list object.  First _N_ elements contain the most recent log lines (same as `/api/console.json`).  Subsequent elements new log lines as they arrive.| _N/A_ |
|`/api/floorplan.json`|Returns the current floorplan state.  _Time parameters_ optional.|Stores a new version of the floorplan in the database.|
|`/api/<Address>/<Service ID>/<Data type>/<Channel number>/value.json`|Returns the current value of given data channel.  _Time parameters_ optional.|| _N/A_ |

## Time parameters

### State at timestamp

The calls that accept _time parameters_ allow requesting historical data from the database.  The historical data is in the same format as current data (i.e. as if no parameters were passed to the call), only data that was current at the point in time given by the parameters is returned instead.

For example a GET call to `/api/sensorino.json?at=1400000000.5` will return the state of all nodes, services and data channels on Tuesday May 13, 2014 at 16:53:20 UTC + 500 milliseconds.

```shell
$ curl http://localhost:8000/api/sensorino.json?at=1400000000.5
```

The time parameters can have two forms: `at` for absolute timestamp or `ago` for relative.  Both forms can not be present in the same call.  Both forms accept integer or fractional values in seconds.

Absolute timestamp are given as UNIX timestamp (time from Epoch in seconds) while relative timestamps are given as number of seconds before the time of the call.  Using the relative form reduces the effect of clock error on the server or client.

### All values within a period

The `/api/<Address>/<Service ID>/<Data type>/<Channel number>/value.json` call also accepts a period form of the time parameters where the period start timestamp is given by the `at0` or `ago0` parameter and the period end is given by `at1` or `ago1`.  If the period end timestamp is not given, the call's timestamp will be used.

For example `/api/10/5/switch/0/value.json?ago0=3600` will return all values of `Switch` channel 0 within service 5 of node at address 10 between one hour ago and now.

```sheel
$ curl http://localhost:8000/api/10/5/switch/0/value.json?ago0=3600
```