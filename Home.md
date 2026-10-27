# c6021light Development Instructions

The documentation of c6021light is split into two parts:

* The [User Manual](https://github.com/deltaphi/c6021light/blob/master/c6021light/doc/c6021light_UserManual.md) tells you how to use c6021light to configure and control your model railroad. The User Manual is checked into the source code repository, as its contents change whenever the implementaiton - and therefore the behavior of the c6021light - change. You can find it by clicking the previous link or by browsing the [c6021light/doc](https://github.com/deltaphi/c6021light/tree/master/c6021light/doc) folder.
* The Development Instructions tell you how to set up a development environment on your local machine to participate in the development of c6021light or to flash new versions of the software onto your board. It also tells you how to connect your computer to the c6021light via the serial console to access the configuraiton options of the c6021light. As these instructions do not change when c6021light changes, they are split out into this wiki.

## Development Instructions

* [Build & Upload](Build-&-Upload) tells you how to install the PlatformIO development environment, how to check out the source code from Git, load it into your IDE and how to flash a new software version onto the c6021light board.
* [Uploading and Debugging Remotely](Uploading-and-Debugging-Remotely) explains how to use a Banana Pi running OpenOCD as a remote upload and debugging host.
* [Connect to Serial Console](ConnectToSerialConsole) contains instructions how to connect a computer to the c6021light serial command line interface to monitor operation of the c6021light or to change its configuration.
