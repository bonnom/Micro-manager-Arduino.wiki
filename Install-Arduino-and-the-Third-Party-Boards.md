This page is an overview of the installation links for Arduino and the respective boards

### Arduino
Arduino offers two solutions, an online editor and a local Integrated development environment (IDE) program.
It is recommended to use the local IDE software.
The page for the software can be found [here](https://www.arduino.cc/en/Main/Software)

### Adafruit
Adafruit makes two programming environments to use on their 32-bit boards. One is circuit python and Arduino. Circuitpython currently doesn't work with micro-manager.
The page for adding Adafruit boards to the Arduino IDE can be found [here](https://learn.adafruit.com/add-boards-arduino-v164/setup)

### Esp32
ESP32 arduino core installation link can be found [here](https://github.com/espressif/arduino-esp32/blob/master/docs/arduino-ide/boards_manager.md)
Also when using an windows version older than Windows 10 driver installation might be needed. There are two types of usb to serial chips used with each their own driver. If you are not sure what IC is used just install both drivers.

These two are the most common type of drivers:
* [SiLabs cp210x](https://www.silabs.com/products/development-tools/software/usb-to-uart-bridge-vcp-drivers)
* [CH340] (https://cdn.sparkfun.com/assets/learn_tutorials/8/4/4/CH341SER.EXE)


### Teensy boards
Teensy requires its own installation software that can be downloaded [here](https://www.pjrc.com/teensy/td_download.html)