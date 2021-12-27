## General notes
* "**Wire length should not be more than 30cm,** though in some circumstances (such as providing power to low power devices) it may be possible to use longer wires. If sending power, data, or binary signals over a longer distance, consider using a cable with an appropriate protocol for the application (e.g. USB)." [source](https://chipwired.com/arduino-cables-and-wires/)

* https://www.powerstream.com/Wire_Size.htm

**22AWG** -- 0.92 max current for power transmission, 7 max current for chassis wiring. Quick Internet searches indicate that 22 gauge should generally work for anything connected to the Arduino. It will also fit into the female pin headers; also, CAN wires are generally 22 gauge so it'll fit into the brassy CAN crimps.

24AWG

26AWG 

## Components

1. Arduino Uno
2. Breaker
3. Potentiometer
4. 12V to 5V Buck
5. Button
6. TalonSRX
7. Servo
8. AMT10 Encoder

## Cables needed

### AMT10 Encoder

[Datasheet](https://www.cuidevices.com/product/resource/amt10.pdf)

Draws VERY little current (like 2mA max). Use 22AWG because the encoder housings (Molex 50-57-9405 Housing, Molex 16-02-0086 Terminals) are sized for 22AWG.

5-pin housings and terminals:
* FEMALE HOUSING: Molex 50-57-9405 Housing
* FEMALE TERMINAL: Molex 16-02-0086 Terminals
* MALE HOUSING: Molex 70107-0004 Housing
* MALE TERMINAL: Molex 16020114 Terminals

Cables for A, B, GND, 5V wires:
* Cable (Arduino to Encoder) 
    * Bare --- Female

### Servo

* PWM Cable
    * Bare --- PWN Female Connector

### TalonSRX

[Talon User Guide](https://www.ctr-electronics.com/Talon%20SRX%20User's%20Guide.pdf)

Cables for CAN:
* CAN wires sticking out of Talon should have either Male or Female Housing
* PWM cable
    * Bare -- Male or Female depending on the Talon
    * Make long enough so that white PWM wire can be twisted in with the other two wires (and be soldered on PWM)

White to Yellow, Black to Green

Cables for V/GND:
* Black and red cables coming out of Talon should already have Anderson connector
* Red/Black Cable
    * Anderson -- Bare (Screwed/soldered? onto Buck Converter)

### Arduino Wires

* Right-side GND: 22AWG
    * Bare --- Male Terminal

### Button

### Buck Converter

VIN+/VIN- have two cables soldered onto them; cables are inside box

VOUT+/VOUT-

## Things coming out of the controls box

* Group of 2 wires for Button
* Group of 2 wires from Button and Encoder to GND
^ can probably be stuck into one hole
* PWM cable from Servo
* PWM cable from Potentiometer
* 3 wires from Encoder
* 2 thicc cables from the Breaker


 