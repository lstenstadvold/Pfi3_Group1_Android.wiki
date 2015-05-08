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


"Firebase uses only HTTPS for security reasons and my Arduino Uno’s microprocessor don’t have enough power for that. In this link you can read what a member of firebase team says about the ssl support. The idea to bypass this issue is to proxy the requests through a server that can speak ssl. In order to achieve this I used the Firebase PHP library that you can find here. Think of it like this Arduino->Php website->Firebase."
[Store Arduino data to Firebase database [Howto]](http://devacron.com/arduino-firebase/)

[Realtime Internet of Things Development with Firebase](https://www.firebase.com/blog/2014-09-22-realtime-iot-dev-with-firebase.html)
A simple project that uses an Arduino connected to Firebase to light up LED's. 

[Interact With the Web in Real-time Using Arduino, Firebase and Angular.js](https://medium.com/code-zen/intro-to-iot-with-arduino-firebase-and-angular-js-ea08c70f41ef)
A project that exemplifies how to integrate Firebase with Arduino. 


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

A User Interaction Model for NFC Enabled Applications<br>
[[http://anokwa.com/publications/2007_PERCOM_NFCInteraction_Paper.pdf]]<br>
"NFC works via magnetic field induction and is designed for simple and safe transfer of data between compatible devices. Effective range is limited to 20
centimeters and data transfer rates peak at 424 kbits/s making it a good technology for scan/touch interactions. NFC goes beyond RFID in that it is a symmetric protocol. Readers can read from tags and other readers directly."

Touch Computing: Simplifying Human to Environment Interaction through NFC Technology<br>
[[http://www.researchgate.net/profile/Juan-Ignacio_Vazquez/publication/237663429_Touch_Computing_Simplifying_Human_to_Environment_Interaction_through_NFC_Technology/links/02e7e529c5994913a9000000.pdf]]<br>
"NFC [3][9] is a short-range wireless connectivity standard that has evolved from a combination of contactless, identification, and networking technologies. The NFC range extends to approximately 20 cm and it is complementary to existing longer range wireless technologies, such as Bluetooth and Wi-Fi. NFC operates in the unregulated radio-frequency band of 13.56 MHz and is interoperable with existing contactless smartcard and RFID standards. A typical exchange using NFC involves an initiator device that initiates and controls the exchange of data and a target device that answers the request from the initiator. The data acquired is usually very precise and structured. It is an open interface platform that allows fast and automatic set-up of wireless networks, which also works as a virtual connector for existing cellular, Bluetooth and wireless 802.11 devices."
(...)
"The adoption of NFC technology through touch interaction, assisted in Java platforms with the MIDP 2.0 Push Registry, will simplify the activation and automatic configuration of sessions with surrounding services. This has been proved by the adoption of the Touch Computing paradigm within our Internet-of-Things enabling platform, namely Sentient Graffiti."


**QR codes**

Alternatively use QR codes and pass user input (when user scans the QR code) through Firebase

Applying QR code in augmented reality application<br>
[[https://vimeo.com/69527068]]

Generating QR code<br>
[[http://phaisarn.com/pdf/CNF-2010-07.pdf]]<br>
“Nowadays, mobile phones with built-in camera are wildly used to recognize the QR code [1-4]. There have been many URL shortening services that automatically generate QR code links to websites such as Goo.gl [5] and Bit.ly [6]. Goo.gl is the first introduced URL shortening service that provides automatically generates QR codes. “

A Museum Mobile Game for Children Using QR-Codes<br>
[[http://www.researchgate.net/profile/Giorgia_Di_Romano/publication/221238522_A_museum_mobile_game_for_children_using_QR-codes/links/09e4150a1040b4bac7000000.pdf]]<br>
“The code can be read by the camera of a normal cellular phone. The QR code can contain an URL as well, so that the phone can connect to a web site.  “
(...)					
“The game requires solving a number of riddles related to museum’s topics. Decoding the first QR Code, first riddle is visualized. The student who solves the riddle has to photograph the a QR Code labelling the solution, i.e. an object to be searched in the museum (Figure 2). An example of riddle might be: “Look for who invented the telephone”. In such case, on a bust or imageof A.G.Bell there will be a code to photograph that will take to the answer to be visualized on the phone: “Alexander Graham Bell invented the phone in 1876”. This will confirm the answer, and give more information or curiosities about the topic, in this case the year of the invention. By photographing the right code, the student will also receive a secret letter, which will be stored, and the next riddle. Otherwise, the student gets an error message and can try again. 

Site to generate  customizable QR code<br>
[[https://www.unitag.io/qrcode]]

Ways to use QR codes<br>
http://www.engadget.com/2013/12/12/borderlands2-qr-code-mobile-app/

http://www.scandit.com/2013/01/10/top-5-creative-uses-of-qr-codes/

https://support.guidebook.com/hc/en-us/articles/202891284-Scavenger-Hunt-Game-QR-Code-Game-

http://www.thegrocer.co.uk/home/topics/technology-and-supply-chain/guinness-shows-pure-genius-with-qr-codes/228863.article

### User feedback
To give instant feedback to users interacting with the object

**LEDs/Lights**


## Costs

Arduino Uno: 200 sek.
Arduino Ethernet shield: around 400-600 sek.
NFC Arduino shield: around 300-400 sek.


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