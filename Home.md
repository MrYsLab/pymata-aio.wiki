![logo](https://raw.github.com/MrYsLab/pymata-aio/master/documentation/images/logo.png)


# UNDER CONSTRUCTION

# So, what Is _pymata_aio_?
It's the _second generation_ of the **PyMata** _easy-to-use_ application programming interface for [Arduino Firmata](https://github.com/firmata/arduino). To provide maximum performance, the concurrency model implemented, takes full advantage of the [Python asyncio library](https://docs.python.org/3/library/asyncio.html), with asyncio tasks and coroutines at its core.

To provide the developer with the maximum amount of design flexibility, three independent APIs are included with this release.
### pymata_core

A pure asyncio  method call API intended for those who wish to use asyncio directly.

### pymata3
This API is intended for those who wish to have all of the performance advantages of pymata_core, but do not wish to work directly with asyncio tasks, coroutines and futures. It is a proxy API for pymata_core, "hiding" the asyncio internal details.

Click here to see a sample use of pymata3.

### pymata_iot
Want to connect communicate with your Arduino over the Internet? This API provides a JSON messaging interface to do so. It runs as an Autobahn WebSocket server application, and is therefore language independent.

Click here to see a sample demonstrating both a Python interface and a JavaScript interface.