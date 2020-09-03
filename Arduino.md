xArm and LeArm servo controller library for Arduino.

## Installation

1. Download or clone the [xArmServoController project on GitHub](https://github.com/ccourson/xArmServoController).
1. Copy the xArmServoController _src_ folder from the project into your Arduino project or the _Arduino libraries_ folder. For Windows, this is usually located at `C:\Users\{your-username}\Documents\Arduino\libraries`.
1. Open an Arduino example sketch with [Arduino IDE](https://www.arduino.cc/).

## Setup

```cpp
xArmServoController(xArmMode mode, Stream &serial_port);
```

The _xArmServoController_ object requires two parameters. The first parameter, `mode` defines the type of arm the object instance will interface with. For xArm use `xArm`. For LeArm use `LeArm`. The second parameter is the `serial_port` definition and may be HardwareSerial or SoftwareSerial. The baud rate must be set to 9600.

For HardwareSerial definitions, refer to [Arduino Serial Communication](https://www.arduino.cc/reference/en/language/functions/communication/serial/).

For SoftwareSerial configuration, refer to [Arduino SoftwareSerial Library](https://www.arduino.cc/en/Reference/SoftwareSerial).

### Example HardwareSerial initialization code

```cpp
#include <xArmServoController.h>

// define servo controller
xArmServoController xarm = xArmServoController(xArm, Serial1);

void setup() {
  // initialize serial port
  Serial1.begin(9600);
  // Your setup here.
}

void loop() {
  // Your code here.
}
```

### Example SoftwareSerial initialization code
```cpp
#include <SoftwareSerial.h>
#include <xArmServoController.h>

// define servo controller
#define rxPin 2
#define txPin 3
SoftwareSerial mySerial =  SoftwareSerial(rxPin, txPin);
xArmServoController xarm = xArmServoController(xArm, mySerial);

void setup() {
  // initialize serial port
  mySerial.begin(9600);
  // Your setup here.
}

void loop() {
  // Your code here.
}
```

## xArmServo struct Object

The xArmServoController library exposes global structure **xArmServo** that is used by some functions.

xArmServo Object:
```cpp
struct xArmServo {
	uint8_t id;
	uint16_t position;
};
```

### xArmServo Object Initialization

Example 1 - Set by properties:
```cpp
#include <xArmServoController.h>

// define servo controller
xArmServoController xarm = xArmServoController(xArm, Serial1);
// define xArmServo object
xArmServo servo;

void setup() {
  // initialize serial port
  Serial1.begin(9600);

  // initialize xArmServo object
  servo.servo_id = 1;    // Set by property
  servo.position = 500;  // Set by property
}

void loop() {
  // set servo 1 to position 500
  xarm.setPosition(servo);

  // loop here indefinately
  while (true) {}
}
```

Example 2 - Set by array initializer:
```cpp
#include <xArmServoController.h>

// define servo controller
xArmServoController xarm = xArmServoController(xArm, Serial1);
// define xArmServo object
xArmServo servo;

void setup() {
  // initialize serial port
  Serial1.begin(9600);

  // initialize xArmServo object
  servo = {1, 500};  // Set by array initializer
}

void loop() {
  // set servo 1 to position 500
  xarm.setPosition(servo);

  // loop here indefinately
  while (true) {}
}
```

Example 3 - An array of servos set by array initializer:
```cpp
#include <xArmServoController.h>

// define servo controller
xArmServoController xarm = xArmServoController(xArm, Serial1);
// define xArmServo object
xArmServo servo;

void setup() {
  // initialize serial port
  Serial1.begin(9600);

  // initialize an array xArmServo objects
  xArmServo servos[] = {{1, 500}, // Set by array initializer
                        {2, 500},
                        {3, 500},
                        {4, 500},
                        {5, 500},
                        {6, 500}};  
}

void loop() {
  // set servo 1 to position 500
  xarm.setPosition(servos);

  // loop here indefinately
  while (true) {}
}
```

## Commands

| Command/Link                                                                                        | xArm               | LeArm
| --------------------------------------------------------------------------------------------------- | ------------------ | -----
| [setPosition](https://github.com/ccourson/xArmServoController/wiki/Arduino_setPosition)             | :heavy_check_mark: | :heavy_check_mark:
| [getPosition](https://github.com/ccourson/xArmServoController/wiki/Arduino_getPosition)             | :heavy_check_mark: | 
| [servoOff](https://github.com/ccourson/xArmServoController/wiki/Arduino_servoOff)                   | :heavy_check_mark: | 
| [actionRun](https://github.com/ccourson/xArmServoController/wiki/Arduino_actionRun)                 | :heavy_check_mark: | :heavy_check_mark:
| [actionStop](https://github.com/ccourson/xArmServoController/wiki/Arduino_actionStop)               | :heavy_check_mark: | :heavy_check_mark:
| [actionSpeed](https://github.com/ccourson/xArmServoController/wiki/Arduino_actionSpeed)             | :heavy_check_mark: | :heavy_check_mark:
| [getBatteryVoltage](https://github.com/ccourson/xArmServoController/wiki/Arduino_getBatteryVoltage) | :heavy_check_mark: | :heavy_check_mark:

## License

All assets are under the [GNU GENERAL PUBLIC LICENSE](https://github.com/ccourson/xArmServoController/blob/master/Arduino/LICENSE) and in the public domain unless otherwise noted.