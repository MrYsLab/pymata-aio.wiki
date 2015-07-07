![logo](https://raw.github.com/MrYsLab/pymata-aio/master/documentation/images/logo.png)


# UNDER CONSTRUCTION

# What Is _pymata_aio_?
Pymata-aio is a Python based [Arduino StandardFirmata](http://firmata.org/wiki/Main_Page)  client, implemented using Python [asyncio](https://docs.python.org/3/library/asyncio.html).

Three independent APIs are offered as part of the release for maximum application development flexibility.. 

The first API, _pymata_core_, is a pure asyncio method call interface for those comfortable with programming directly with asyncio.

The second API, _pymata3_, implements a proxy method call interface shielding the user from asyncio. It is the first of two pymata_aio _"plugin"_ APIs that use pymata_core as its engine.

The last API, _pymata_iot_, is implemented as an [Autobahn](http://autobahn.ws/python/) WebSocket server. It uses a JSON message interface. This allows the client to be language independent. Most modern web browsers implement the WebSocket protocol, so creating a JavaScript web based Arduino interface is easily accomlished with pymata_iot. 


It includes three separate APIs:

It is the next generation of the PyMata API implementing an Python client, supporting the [Firmata](http://firmata.org/wiki/Main_Page) Protocol. 

It has been implemented with the Python [asyncio](https://docs.python.org/3/library/asyncio.html) library allowing for a state of the art non-blocking asynchronous i/o implementation