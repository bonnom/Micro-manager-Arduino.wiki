## Introduction
The M0, M4 boards from Adafruit and the esp32 boards work on 3.3V and don't have 5V tolerant inputs.
This means that putting a 5V signal on these boards can damage the device.
This is a problem because the majority of laboratory equipment send out digital signals at 5V!

"Level conversion" (Also called Level Shifting) is needed to connect these boards with the output of a 5V device.

In this case this means that a 5V signal gets lowered to 3.3V.

## Converting the voltage
### Methods
There are multiple methods of converting the 5V signal to 3.3V.
* Using MOSFETS (preferred)
* a specialized IC that converts the signal
* Voltage divider made with resistors
* Using the voltage drop of an LED or normal diode
* Zener Diode

## Pros and cons of each methods
### MOSFETS (preferred)
* Pros
  * Bidirectional this means that it can shift signals in both directions
  * Easy to use
  * Breakout boards available from a lot retailers
  * Small footprint, this is useful when designing your own PCB

* Cons
  * Limitations are not as good documented compared to other options
  * Extra resistors needed (not needed when getting an breakout board)
  * When a 5V device is disconnected or has high impedance, the 3.3V output is always high

### Voltage level shifter IC
* Pros
  * Many different types available
  * Many are bidirectional, this means that it can shift signals in both directions
  * Good documentation on the limitations of the ICs
  * Possible to buy breakout board for example from Adafruit
  * Small footprint ICs available, this is useful when designing your own PCB

* Cons
  * Many options available with each having there own limitations
  * Hard to choose the correct IC

### Voltage Divider
* Pros
  * Easy
  * Uses only resistors, what are usually available in laboratory environments
* Cons, 
  * 5V source impedance and 3.3V input impedance must be negligible compared to resistors
  * Unidirectional and only possible to convert signal from 5V to 3.3V
  * Limitations can be annoying

### Using the voltage drop of an LED or normal diode
* Pros
  * Easy to use
  * Components are easy to get
* Cons
  * Not always reliable
  * Unidirectional and only possible to convert signal from 5V to 3.3V
  * Limitations are not always well documented
  * Extra resistors needed otherwise LED or diode might get destroyed

### Clamping the voltage with a Zener diode
* Pros
  * Small footprint
  * Limitations can be well known
* Cons
  * Unidirectional 
  * Extra electronic knowledge required
