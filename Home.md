![logo](https://raw.github.com/MrYsLab/pymata-aio/master/documentation/images/logo.png)


# UNDER CONSTRUCTION

# So, what Is _pymata_aio_?
It is an [Arduino StandardFirmata](http://firmata.org/wiki/Main_Page)  client, implemented using the Python [asyncio](https://docs.python.org/3/library/asyncio.html) library. Python _asyncio,_ allows concurrency challenges to be met simply and efficiently.

Pymata_aio includes three independent APIs designed to allow a developer to meet their needs in the most flexible way possible. All three APIs implement event notification using both a callback strategy as well as a polling strategy. In addition, all three APIs allow the application to optionally set a threshold monitoring point for each pin. When a threshold is met, a time stamped event message is generated.

The first API, _pymata_core_, is a pure asyncio method call interface for those comfortable with programming directly with asyncio. This API is the foundation of pymata_aio.

The second API, _pymata3_, implements a proxy method call interface for pymata_core.  "hiding" the asyncio details from the user without losing any functionality.

The last API, _pymata_iot_, is implemented as an [Autobahn](http://autobahn.ws/python/) WebSocket server application. It uses a JSON message interface providing a totally language independent solution that communicates over the internet. To illustrate the language independent nature of pymata_iot, both Python and JavaScript examples will be provided [here](https://github.com/MrYsLab/pymata-aio/wiki/PymataIOT-Usage-Notes). PymataIOT is the second of two pymata-aio _"plugin"_ APIs.
