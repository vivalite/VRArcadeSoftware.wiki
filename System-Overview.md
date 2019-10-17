# Component Overview
## Server Service
The server service is installed on server. Acting as centre control point that all client daemon, Management GUI, Barcode Scanning Dashboard connecting to. It keeps all configurations in database and coordinate the whole system.

Server service also interface with booking system (Bookeo) and pulling the latest online booking information to the local.

Technology: .NET C# 4.6, MySQL

## Client Daemon
The client daemon is installed on all production VR gaming station computers. Featuring an In-VR headset game menu and a VR dashboard to exit the game. Also have the ability to turn on/off/reboot computers and enable / disable USB/PS2 port for security reason.

Technology: .NET C# 4.6, Unity Engine 5.3.6.1, SteamVR SDK, Windows DDK

## Barcode Scanning Dashboard
This is a standalone micro-computer that build based on Raspberry PI, LCD touch screen, barcode scanner, speaker. Using hardended Linux as the operation system. The LCD will tell customer the current status of the VR gaming computer it linked to and the customer can scan barcode to turn on the station and begin a new session.

Technology: Raspbian, C# Mono

## Management System Client
This is the graphic user interface running on management computer (Usually front desk laptop or windows based tablet). This software enables manager to start / end a timed / non-timed session. Also featuring computer managing features such as turn on/off/reboot computers, lock /unlock all USB/PS2 ports. Through this software it interfacing POS printer and in charge of printing barcode that turn on/off/reboot computers. Management GUI does not directly control any client. It connects to the server to facility all management functions.

Technology: .NET C# 4.6, Telerik WinForm Control

## Waiver Signing Station
This is the electronic version of waiver signing web software that customer sign before start session. When entering correct booking reference, a session start barcode will be automatically printed. If no reference code is entered, the sign-in will be show up on the Management System Client and a store clerk will decide if to turn on a computer or not.

Technology: PHP7, MySQL, JQuery, Bootstrap, SASS, Ajax

