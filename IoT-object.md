# IoT object

Our concept includes some kind of interactive object. This in addition to the app and the display screen. This object is intended to be placed in Niagara's garden. The function with the object is to register app-users that interact with it and to reveal or generate the 'virtual treasures' that can be found on certain 'treasure locations'.

### Minimum functionality

The primary abilities of this object are:
- Internet connectivity
- Firebase integration
- User communication directly to the object
- Feedback to user interaction

## Object parts
### Base module

There are two very common options for creating an internet connected object that can register user input; by using an Arduino or by using a Raspberry Pi. The Raspberry Pi is a small single board computer running a version of Linux while the Arduino is a micro controller board made specifically for easy prototyping of electronic devices. Both have general purpose input/output (GPIO) pins.

The Arduino has better capabilities for wiring up inputs/outputs and this, together with that we are already familiar with development for the Arduino platform, make it better suited to be the brains of the 'IoT-plant'. The Raspberry Pi, however, comes with better internet connectivity even in its more basic models and is a cheaper option than the Arduino Uno where you need to add a wifi-/ethernet-shield. A cheap wifi dongle can be plugged directly into the Pi.

Arduino executes in real time where as Raspberry Pi multitasks. This can result in flicker occuring while using a Pi for GPIO depending on processor priorities.

### Internet connectivity

To let the Arduino communicate to the Firebase cloud it must be connected to the internet.  There are a few different options for doing this.

**Connected to computer**
This could be satisfactory for presentation purposes and would also be free. However, it would also need a program running on the computer to send/receive data from Arduino/Firebase. The complexity would not be less and a more complete solution is preferable.

**Wifi-/Ethernet-shield**
An extra module is placed on top of a common Arduino Uno. This can connect to the internet through either wifi or a ethernet cable. Wifi will probably be better for the mobility of the finished object. Even while the object itself will be stationary and wired up to a electric outlet it is much preferred to not have to draw an ethernet cable outdoors. That said, Mah's wifi-coverage/connection is not the best. (Hopefully the new building will be equipped with new routers.)

An Arduino Uno costs 200 sek.
A shield will cost around 400-600 sek.

**Arduino Yún**
This Arduino board comes equipped with both wifi antennas and a ethernet jack. This negates the problem of how it needs to be connected and depending on the situation it can take either or.

It costs 500 sek on Arduino's store page.

**Using both Arduino AND Raspberry Pi**

Here is an example from Firebase's blog where both the Raspberry Pi and Arduino Uno are combined to create an IoT object.<br>
[[https://www.firebase.com/blog/2014-09-22-realtime-iot-dev-with-firebase.html]]

### Firebase integration

**REST api**


###User communication
for user interaction with object

**NFC**

The easiest way to implement NFC capabilities in the IoT object would be to use an Arduino shield. Adafruit make one popular such shield based on the PN532 chip-set. It is also available as a breakout board.

Such a shield will cost around 300-400 sek.

The Adafruit-PN532 library<br>
[[https://learn.adafruit.com/adafruit-pn532-rfid-nfc/arduino-library]]

Some really useful information about NFC<br>
[[https://learn.adafruit.com/adafruit-pn532-rfid-nfc/about-nfc]]

RFID vs. NFC: What’s the Difference?<br>
[[http://blog.atlasrfidstore.com/rfid-vs-nfc]]

**Bluetooth**

**QR codes**

Alternatively use QR codes and pass user input (when user scans the QR code) through Firebase

### User feedback
To give instant feedback to users interacting with the object

**LEDs/Lights**


## Costs

## Links
[[https://www.firebase.com/blog/2014-09-22-realtime-iot-dev-with-firebase.html]]

**How to wire up an led to a Raspberry Pi**<br>
Using GPIO on Raspberry Pi to blink an LED<br>
[[http://www.rpiblog.com/2012/09/using-gpio-of-raspberry-pi-to-blink-led.html]]
LED Blinking with Raspberry Pi<br>
[[http://www.instructables.com/id/Blinking-LED-with-Raspberry-Pi-1/]]

**How to connect Arduino to Firebas using a computer**<br>
Interact With the Web in Real-time Using Arduino, Firebase and Angular.js<br>
[[https://medium.com/code-zen/intro-to-iot-with-arduino-firebase-and-angular-js-ea08c70f41ef]]<br>
Arduino YUN, AngularJS and Firebase (with CURL): realtime data<br>
[[http://www.fabiobiondi.com/blog/2014/02/arduino-yun-angularjs-and-firebase-with-curl-realtime-data/]]