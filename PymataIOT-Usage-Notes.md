JSON messaging is used to communicate between PyMataIOT and your application.
The format for these messages can be found here:

Scroll down to the _**Method Detail**_ section. The parameter field describes the message format for a message coming from your application to pymata_iot. The return field describes the format of messages sent from pymata_aio to your application. 

These messages are totally asynchronous so your application must be ready to receive them at any time. For example, after setting a pin as an input pin (either analog or digital), pymata_aio will start sending data change messages as soon as they start arriving.

### [Click here] (https://gist.github.com/MrYsLab/fc6d9def21832f4b743b) to see the code for a simple html/JavaScript example.