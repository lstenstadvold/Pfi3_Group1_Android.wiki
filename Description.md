# Treesure Hunt


## The concept

_Treesure Hunt_ is an art-game concept in where we merged nature and virtual elements to create a beautiful experience.

The game play is based on the classic treasure hunt game on where the players would find different hidden clues in order to find the treasure.

On this concept the clues are actually _items_ that the garden needs in order to turn the lights on and play sounds. The _items_ would be hidden behind QR codes located in different areas of the building, and the players would have to collect (scan the QR code) and bring back to _the garden_ all the items that show in the map located at the rooftop garden.

When the garden got all the _items_ , it will give a reward to the players: The garden will light up, and play a sequence of beautiful light patterns and sounds, creating a relaxing and enjoyable environment on where to take a break, do homework, study or just hang out with classmates.


## Goal

The goal of this concept is to attract people to the garden area, offering them and fun and casual experience together with the people in the garden.

## Location context

_Treesure Hunt_ is meant to be located at the rooftop of Niagara, the new MAH building. The idea is to make that green recreational area more enjoyable for those in need of a fun break or just to relax and enjoy the environment at roof top garden.

The concept is also meant to create interactive light decorations during holiday seasons in where the daylight time is shorter and the experience can be better appreciated on darker days.

## Target group 

The target group is mainly students at MAH and teachers, but visitors such as other university teachers or other people holding lectures could also enjoy the experience as well.

## Game play flow and Interaction

To interact with the garden, the people would have to check on the map to see what areas are the items hidden.

The user would have to go to that area and try scanning different QR codes with a mobile phone, until he/she finds the hidden item. 

Once the item is obtained the person would have to go back up to the rooftop and give the item back to the garden by placing the mobile phone next to the item reader.

The garden would reward the user by triggering the light and sound display.

## Technical details

_Treesure Hunt_ is as concept developed with help of different technologies and operative system platforms:

**Arduino** connected to the Internet (to a server connected to Firebase) to control the light installation aspect for the IoT Tree

**QR code** technology used as checkpoints for the treasure point

**NFC** technology as a way to interact with the IoT tree, registering the user’s mobile phone as input

**Android Studio** to create the interface and logic of the application

**Eclipse** and **Swing** for creating the interface and logic of the public screen

**Firebase** to manage real-time updates between each of the product’s components (IoT tree, app, screen)

**Graphic design software** to develop images, animations, and other graphical aspects of the design

## Concept modules

The concept is divided into four modules:

**IoT object (The garden):** This module involves the Arduino UNO board connected to a Raspberry Pi. Those two devices would connect directly to a series of LED lights arranged in different string chains, that would hang from the trees in the garden.
 
**Android App:** This module involves Android studio and android phones.

**Main screen (The map):** This part of the concept uses Java Eclipse to create a map on where the items are going to be displayed. 

**Treasure Item:** This module is going to be based on Graphic design and QR codes, to be placed around the building to be used later on to find the items.

