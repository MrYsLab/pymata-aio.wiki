![logo](https://raw.github.com/MrYsLab/pymata-aio/master/documentation/images/logo.png)


# UNDER CONSTRUCTION

# So, what Is _pymata_aio_?
It's the _second generation_ of the **PyMata** _easy-to-use,_ application programming interface for [Arduino Firmata](https://github.com/firmata/arduino). To provide maximum performance, it uses the [Python asyncio library](https://docs.python.org/3/library/asyncio.html) at its core. 

To provide the developer with the maximum amount of design flexibility, three independent APIs are included with this release.
### pymata_core

A pure asyncio  method call API intended for those who wish to use asyncio directly. The asyncio _task/coroutine/futures_ model is used and exposed by _pymata_core_.

Click here to see a sample use of pymata_core.

### pymata3
This API is intended for those who wish to have all of the performance advantages of pymata_core, but do not wish to work directly with asyncio tasks, coroutines and futures. It is a proxy API for pymata_core, "hiding" the asyncio details from the application.

Click here to see a sample use of pymata3.

### pymata_iot
Would you like to **_connect_** and control your **_Arduino over the Internet_**? The pymata_iot API allows you to easily accomplish this through a set of JSON messages. It is a ready to run, Autobahn WebSocket server application. Because it uses JSON messaging, it is totally language independent!

Click here to see a sample demonstrating both a Python interface and a JavaScript interface.