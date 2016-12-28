# ArduinoBoard
The ArduinoBoard on the ICARUS Rover is used to direct the I/O operations via Arduino Shields.  The ArduinoBoards are primarily connected to [ControlModules](https://github.com/dgitz/icarus_rover_v2/wiki/ICARUS_ROVER_V2_CONTROLMODULE), but may also be connected to [ComputeModules](https://github.com/dgitz/icarus_rover_v2/wiki/ICARUS_ROVER_V2_COMPUTEMODULE) as needed.  The ICARUS Rover is designed to be as scalable as possible, as such every ArduinoBoard installed on the Rover has the same software.  The ArduinoBoard is configured at run-time, including initializing any/all shields, assigning pins, getting default values for each pin, etc.  

The following Shields are currently supported:
## ServoShield
The ServoShield ([reference](https://www.adafruit.com/product/1411)) is used to generate PWM Signals for the Servos and Speed Controllers on the Robot.  

## LCDShield (Soon)
The LCDShield ([reference](http://osepp.com/products/shield-arduino-compatible/16x2-lcd-display-keypad-shield/)) is used to visually see current Robot Diagnostics and for user input.

# Configuration
The software for each installed ArduinoBoard is the same.  However, due to the way the ControlModule process works, a unique ID is required on each ArduinoBoard.  This ID is used by the ControlModule to automatically scan for all ArduinoBoards, thus not requiring specifiying the USB device (such as /dev/ttyUSB0).

# Operation
