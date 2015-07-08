![logo](https://raw.github.com/MrYsLab/pymata-aio/master/documentation/images/logo.png)


# UNDER CONSTRUCTION

# So, what Is _pymata_aio_?
It is a Python [Arduino StandardFirmata](http://firmata.org/wiki/Main_Page)  client, implemented using the Python [asyncio](https://docs.python.org/3/library/asyncio.html) library. The _asyncio_ library offers an efficient, non-blocking, I/O concurrency programming model. Internally, the pymata_aio implementation appears as simple, sequential code, yet asyncio offers efficient concurrency without the complexities of protecting critical regions of code. 

Three independent APIs are offered as part of the release for maximum application development flexibility.. 

The first API, _pymata_core_, is a pure asyncio method call interface for those comfortable with programming directly with asyncio.

The second API, _pymata3_, implements a proxy method call interface shielding the user from asyncio. It is the first of two pymata_aio _"plugin"_ APIs that use pymata_core as its engine.

The last API, _pymata_iot_, is implemented as an [Autobahn](http://autobahn.ws/python/) WebSocket server. It uses a JSON message interface allowing the client to be totally language independent. Both Python and JavaScript examples are provided [here](https://github.com/MrYsLab/pymata-aio/wiki/PymataIOT-Usage-Notes). PymataIOT is the second of two pymata-aio _"plugin"_ APIs.
