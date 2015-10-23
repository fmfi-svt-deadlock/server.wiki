Project Gate
============

System for unlocking doors using RFID cards
-------------------------------------------

This project aims to create a system for our university that will allow ISO/IEC 14443a compatible cards (ISICs or ITICs) to be used for accessing doors. We will provide a complete system for managing access rules (integrated with the university's electronic info system), and the embedded hardware and software.

Here is a Trello board you can use to monitor the development progress: https://trello.com/b/eUShodyG

Architecture
------------

[[architecture.png]]

[[Larger version|architecture.png]]

### Server

centralized "manager" of the rest of the system:
  - database storing info about who can open which door (for details see [[Data Model]])
  - compiles the access rules into something the devices can use, pushes these to the devices
  - auxiliary functions: firmware updates, current time ("NTP")
  - stores logs from devices

### Controller

given a Card ID, decides whether to open the door
  - controls a single door
  - communicates with the server (gets access rules, sends logs) and one or two readers
    - See [[Controller ↔ Server Protocol]]
  - can make decisions offline -- when the server is inaccessible but the controller is still powered, its door functions (Model B only)
  - [[Controller]] (TODO, describes what controller is, its internal architecture and differences between Model A and B)
  - [[Controller Behavior]]

### Reader

the ISIC reader ("the box")
  - user-visible -- provides the user interface
  - allows Controller to communicate with the Card 
  - more (probably one or two) of them can be connected to one controller (e.g. inside and outside). See [[Controller ↔ Reader Protocol]]