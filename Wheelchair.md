## Circuit
[Circuit Diagram](https://slack-files.com/T023P5ETH2T-F02S1JME962-b358ec4f91)

## General notes

* https://www.powerstream.com/Wire_Size.htm

**22AWG** -- 0.92 max current for power transmission, 7 max current for chassis wiring. Quick Internet searches indicate that 22 gauge should generally work for anything connected to the Arduino. It will also fit into the female pin headers; also, CAN wires are generally 22 gauge so it'll fit into the brassy CAN crimps.

TODO add max wire gauge (any gauge smaller will accommodate more current)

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

Cables for A, B, 5V wires:
* 3-wire Cable (Arduino to Encoder) 
    * Male Latch Housing --- Female Latch Housing (Encoder port) (outside CBOX)
    * Bare --- Female Latch Housing (inside CBOX)
* Encoder GND wire
    * Male 1-Pin Housing --- Female 1-Pin Housing (outside)
    * Bare --- Female 1-Pin Housing (inside)

_CBOX CONNECTION: LATCH HOUSING + 1-Pin Housing_

### Servo

*Replace PWM connectors w/ latch connectors*

* PWM Cable
    * Bare --- Female Latch Connector (inside CBOX)
    * May need another cable... depending on how far the Servo is from the CBOX and how long the built-in PWM Servo cable is

_CBOX CONNECTION: PWN CABLE PORT_

### TalonSRX

[Talon User Guide](https://www.ctr-electronics.com/Talon%20SRX%20User's%20Guide.pdf)

Cable connected to Talon CAN wires:
* PWM cable
    * Bare -- Male or Female depending on the Talon (inside CBOX)
        * Make long enough so that Black PWM wire can be twisted in with the other two wires (and be soldered on PWM)

White to Yellow, Black to Green

Cables for V/GND:
* Black and red cables coming out of Talon should already have Anderson connector
* Check BREAKER section

### Other Wires

* Triple wire twist from Button/TalonSRX/Encoder
    * [Whatever connection the component requires] --- 2 wires --- Latch Housing
    * Latch Housing --- Bare
    * Bare --- Male Terminal (22AWG)
* Double wire twist from Potentiometer/Encoder
    * Bare --- Male Terminal (22AWG)
* Double wire twist from Encoder/Button
    * Bare --- Male Terminal (22AWG)

_CBOX CONNECTION: LATCH HOUSING_

### Button

* For LED V+ and NC wires:
    * Whatever the button connection is for LED V+ and NC wires --- Latch Housing (outside CBOX)
    * Bare --- Latch Housing (inside CBOX)

* GND wire:
    * Whatever the button connection is for GND --- 1-Pin Housing (outside)
    * Bare --- 1-Pin Housing (inside)

_CBOX CONNECTION: LATCH HOUSING + 1-Pin Housing_

### Breaker

Two cables, both split into 3. 

1st Cable: V+ (+12V) (Black)
* Ring crimp --- Bare
* 3 cables
    * Bare --- 1 Anderson Connector
    * Bare --- Bare
    * Bare --- Soldered onto Buck

2nd Cable: Other V+ (Red)
* Ring crimp -- Bare
* 3 cables
    * Bare --- 1 Anderson Connector 
    * Bare --- Bare
    * Bare --- Soldered onto Buck

_CBOX CONNECTION: NOTHING_

### Potentiometer

*Replace PWM connectors w/ latch connectors*

* PWM Cable for OTB/VCC/GND (connects Potentiometer to Controls Box)
* PWM Cable (inside Controls Box)
    * Then 5V Wire from Encoder is twisted with the VCC wire

_CBOX CONNECTION: PWM CABLE PORT_

## Things coming out of the controls box

* Group of 2 wires for Button
* Button ground wire
* Encoder ground wire
* 3 wires from Encoder
* PWM cable from Servo
* PWM cable from Potentiometer
* 2 thicc (?) cables from the Breaker


 