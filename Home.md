# NOT USED - ARCHIVED

# ArduinoBoard
The ArduinoBoard on the [ICARUS Rover](https://github.com/dgitz/icarus_rover_v2/wiki) is used to direct the I/O operations via Arduino Shields.  The ArduinoBoards are primarily connected to [ControlModules](https://github.com/dgitz/icarus_rover_v2/wiki/ICARUS_ROVER_V2_CONTROLMODULE), but may also be connected to [ComputeModules](https://github.com/dgitz/icarus_rover_v2/wiki/ICARUS_ROVER_V2_COMPUTEMODULE) as needed.  The ICARUS Rover is designed to be as scalable as possible, as such every ArduinoBoard installed on the Rover has the same software.  The ArduinoBoard is configured at run-time, including initializing any/all shields, assigning pins, getting default values for each pin, etc.  

Although in theory any type of Arduino Board can be used, the following are a list of currently supported Boards:
* Arduino Mega 2560
* Arduino Uno (soon)

The following Shields are currently supported:
## ServoShield
The ServoShield ([reference](https://www.adafruit.com/product/1411)) is used to generate PWM Signals for the Servos and Speed Controllers on the Robot.  

## LCDShield (Soon)
The LCDShield ([reference](http://osepp.com/products/shield-arduino-compatible/16x2-lcd-display-keypad-shield/)) is used to visually see current Robot Diagnostics and for user input.

## TerminalBlockShield (Soon)
The TerminalBlockShield is used to provide easy and stable access to all native GPIO pins on an ArduinoBoard.

# Configuration
The software for each installed ArduinoBoard is the same.  However, due to the way the ControlModule process works, a unique ID is required on each ArduinoBoard.  This ID is used by the ControlModule to automatically scan for all ArduinoBoards, thus not requiring specifiying the USB device (such as /dev/ttyUSB0).

Currently this ID is specified in the software, but will eventually be set by grounding Digital Input pins on an installed Screw Shield.

There is currently a maximum limit on the number of Shields that can be installed, 4.  This is due to the physical connections of an ArduinoBoard, and to the limited speed of the Serial connection between the ControlModule and each ArduinoBoard.

# Operation
The following is a list of operations the ArduinoBoard performs, starting when it first powers on.

1. Initialize all Variables, Structures and Serial Ports.
1. Change Current State to: BOOT
1. Scan the I2C Bus for all available Devices.
1. Read its assigned ID (soon).
1. Scan the SPI Bus for all available Devices (soon).
1. Change Current State to: INITIALIZING
1. Wait for communication with a ControlModule

 When a ControlModule starts, it will automatically configure each ArduinoBoard.  The following are a list of operations the ControlModule and ArduinoBoard will perform to finish the initializing operation.

1. Receive the Shield Configuration information and initialize all shields.
1. Change Current State to: SHIELDS_CONFIGURED
1. Receive the Digital I/O Configuration information for each appropriate Shield and initialize all ports as appropriate.
1. Receive the Analog Input Configuration information for each appropriate Shield and finish initializing all ports as appropriate.
1. Change State to: INITIALIZED
1. Receive the Default Value Configuration information for each appropriate Shield and assign to each port.
1. At this time, the ControlModule current state should be: RUNNING.  If so, change State to: RUNNING.
