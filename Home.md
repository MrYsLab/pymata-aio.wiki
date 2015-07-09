![logo](https://raw.github.com/MrYsLab/pymata-aio/master/documentation/images/logo.png)


# UNDER CONSTRUCTION

# So, what Is _pymata_aio_?
It's the _second generation_ of the **PyMata** _easy-to-use,_ application programming interface for [Arduino Firmata](https://github.com/firmata/arduino). It uses the [Python asyncio library](https://docs.python.org/3/library/asyncio.html) at its core, for maximum concurrency performance. 

This release includes three independent APIs, affording the design developer maximal design flexibility.
## Three APIs Included:

### pymata_core
A pure asyncio  method call API intended for those who wish to use asyncio directly. It exposes its underlying asyncio _task/coroutine/futures_ model to the developer.

[Click here for a link to sample code illustrating pymata_core in use.](https://github.com/MrYsLab/pymata-aio/wiki/PymataCore-Usage-Notes).

### pymata3
This API is intended for those who wish to have all of the performance advantages of pymata_core, but do not wish to work directly with asyncio tasks, coroutines and futures. It is a proxy API for pymata_core, "hiding" the asyncio details from the application.

[Click here for a link to sample code illustrating pymata3 in use.](https://github.com/MrYsLab/pymata-aio/wiki/Pymata3-Usage-Notes)
### pymata_iot
Would you like to **_connect_** and control your **_Arduino over the Internet_**? The pymata_iot API allows you to easily accomplish this through a set of JSON messages. It is a ready to run, Autobahn WebSocket server application and Because it uses JSON messaging, it is totally language independent!

[Click here for a link to an HTML/JavaScript web page example that communicates with pymata_iot.](https://github.com/MrYsLab/pymata-aio/wiki/PymataIOT-Usage-Notes).