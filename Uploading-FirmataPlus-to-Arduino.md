
**_FirmataPlus_** is an enhanced version of StandardFirmata that is included with this distribution.

PLEASE NOTE: **FirmataPlus** is different than StandardFirmataPlus. StandardFirmataPlus **WILL NOT WORK CORRECTLY**.

FirmataPlus provides support for:

1. HC-SR04 Sonar distance devices
1. Rotary Encoder (not supported for FirmataPlus32u4)
1. Stepper Motor Support
1. Piezo tone generation.

Leonardo and Mega 2560 users, please upload **_FirmataPlus32u4_** instead of FirmataPlus



**FirmataPlus** is distributed as a zip file. If you downloaded the pyamta_aio distribution from Github and extracted the files, you will find a libraries.zip file in the FirmataPlus directory. You can also directly download it [here](https://github.com/MrYsLab/pymata-aio/blob/master/FirmataPlus/libraries.zip). Click on the "view raw" button to download.

Open the Arduino IDE and select File/Preferences to determine your _sketchbook_ location. 

![](https://github.com/MrYsLab/pymata-aio/blob/master/documentation/images/arduinoSketchDir.png)

Close the Arduino IDE and extract the libraries.zip file into the sketchbook location directory.

Re-open the Arduino IDE, select File/Examples/FirmataPlus/FiramataPlus and upload to your Arduino.

![standardfirmata](https://github.com/MrYsLab/pymata-aio/blob/master/documentation/images/firmataplus.png)

## SPECIAL NOTE: 

If you have compiler warnings enabled in the Arduino IDE, you may see several warnings appear. They may be safely ignored. You can turn warnings off, by going to File/Preferences in the IDE and click on *Compiler warnings None*. Below is a sample of some warnings that are harmless and can be ignored.
```
/home/afy/Arduino/libraries/FirmataPlus/examples/FirmataPlus/FirmataPlus.ino:39:1: warning: "/*" within comment [-Wcomment]
 /*
 ^
/home/afy/Arduino/libraries/FirmataPlus/examples/FirmataPlus/FirmataPlus.ino:48:29: warning: extra tokens at end of #include directive
 #include <ooPinChangeInt.h> https://code.google.com/p/arduino-pinchangeint/downloads/detail?name=pinchangeint-v2.19beta.zip
                             ^
/home/afy/Arduino/libraries/FirmataPlus/examples/FirmataPlus/FirmataPlus.ino:49:25: warning: extra tokens at end of #include directive
 #include <AdaEncoder.h> https://code.google.com/p/adaencoder/downloads/detail?name=adaencoder-v0.7beta.zip
                         ^
In file included from /home/afy/Arduino/libraries/FirmataPlus/examples/FirmataPlus/FirmataPlus.ino:48:0:
/home/afy/Arduino/libraries/ooPinChangeInt/ooPinChangeInt.h: In constructor 'PCintPort::PCintPort(int, volatile uint8_t&)':
/home/afy/Arduino/libraries/ooPinChangeInt/ooPinChangeInt.h:200:12: warning: 'PCintPort::firstPin' will be initialized after [-Wreorder]
  PCintPin* firstPin;
            ^
/home/afy/Arduino/libraries/ooPinChangeInt/ooPinChangeInt.h:196:19: warning:   'const uint8_t PCintPort::PCICRbit' [-Wreorder]
  const  uint8_t   PCICRbit;
                   ^
/home/afy/Arduino/libraries/ooPinChangeInt/ooPinChangeInt.h:164:2: warning:   when initialized here [-Wreorder]
  PCintPort(int index,volatile uint8_t& maskReg) :
  ^
/home/afy/Arduino/libraries/ooPinChangeInt/ooPinChangeInt.h: In member function 'void PCintPort::PCint()':
/home/afy/Arduino/libraries/ooPinChangeInt/ooPinChangeInt.h:381:10: warning: unused variable 'thisChangedPin' [-Wunused-variable]
  uint8_t thisChangedPin, changedPins;
          ^
/home/afy/Arduino/libraries/FirmataPlus/examples/FirmataPlus/FirmataPlus.ino: In function 'void sysexCallback(byte, byte, byte*)':
/home/afy/Arduino/libraries/FirmataPlus/examples/FirmataPlus/FirmataPlus.ino:849:36: warning: ISO C++ forbids converting a string constant to 'char*' [-Wwrite-strings]
           printData("argc = ", argc) ;
                                    ^
/home/afy/Arduino/libraries/FirmataPlus/examples/FirmataPlus/FirmataPlus.ino:767:23: warning: variable 'encoder' set but not used [-Wunused-but-set-variable]
     static AdaEncoder encoder = 
                       ^
/home/afy/Arduino/libraries/FirmataPlus/examples/FirmataPlus/FirmataPlus.ino:545:8: warning: unused variable 'pin' [-Wunused-variable]
   byte pin ;// used for tone
        ^
/home/afy/Arduino/libraries/FirmataPlus/examples/FirmataPlus/FirmataPlus.ino:546:7: warning: unused variable 'frequency' [-Wunused-variable]
   int frequency ;
       ^
/home/afy/Arduino/libraries/FirmataPlus/examples/FirmataPlus/FirmataPlus.ino:547:7: warning: unused variable 'duration' [-Wunused-variable]
   int duration ;
       ^
/home/afy/Arduino/libraries/ooPinChangeInt/ooPinChangeInt.h: In function 'attachInterrupt.constprop':
/home/afy/Arduino/libraries/ooPinChangeInt/ooPinChangeInt.h:319:18: warning: 'tmp' may be used uninitialized in this function [-Wmaybe-uninitialized]
  else tmp->next=p;
```