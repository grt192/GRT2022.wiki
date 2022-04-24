Resources/documentation of off-season projects.
Currently houses:
* Wheelchair wiring notes

# Wheelchair Wiring Notes

[Circuit Diagram](https://slack-files.com/T023P5ETH2T-F02S1JME962-b358ec4f91)

https://www.powerstream.com/Wire_Size.htm

**Components**

1. Arduino Uno
2. Breaker
3. Potentiometer
4. 12V to 5V Buck
5. Button
6. TalonSRX
7. Servo
8. AMT10 Encoder

**Cables needed**

**AMT10 Encoder**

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

**Servo**

*Replace PWM connectors w/ latch connectors*

* PWM Cable
    * Bare --- Female Latch Connector (inside CBOX)
    * May need another cable... depending on how far the Servo is from the CBOX and how long the built-in PWM Servo cable is

_CBOX CONNECTION: PWN CABLE PORT_

**TalonSRX**

[Talon User Guide](https://www.ctr-electronics.com/Talon%20SRX%20User's%20Guide.pdf)

Cable connected to Talon CAN wires:
* PWM cable
    * Bare -- Male or Female depending on the Talon (inside CBOX)
        * Make long enough so that Black PWM wire can be twisted in with the other two wires (and be soldered on PWM)

White to Yellow, Black to Green

Cables for V/GND:
* Black and red cables coming out of Talon should already have Anderson connector
* Check BREAKER section

**Other Wires** (for soldering)

* Triple wire twist from Button/TalonSRX/Encoder
    * Bare --- Male Terminal (22AWG)
* Double wire twist from Potentiometer/Encoder
    * Bare --- Male Terminal (22AWG)

_CBOX CONNECTION: LATCH HOUSING_

**Button**

* LED V+ / NC / GND wires:
    * Whatever the button connection is --- Latch Housing (outside CBOX)
    * Bare --- Latch Housing (inside CBOX)

_CBOX CONNECTION: LATCH HOUSING + 1-Pin Housing_

**Breaker**

Two 6AWG cables, both split into 3. 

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

**Potentiometer**

*Replace PWM connectors w/ latch connectors*

* PWM Cable for OTB/VCC/GND (outside)
* PWM Cable (inside)

_CBOX CONNECTION: PWM CABLE PORT_

**Things coming out of the controls box**

* 3 Button wires
* Encoder ground wire
* 3 wires from Encoder
* PWM cable from Servo
* PWM cable from Potentiometer
* 2 thicc (?) cables from the Breaker

# Arduino - Encoders

Quad encoder: [AMT102-V](https://www.digikey.com/en/products/detail/cui-devices/AMT102-V/827015)

Datasheet: https://www.cuidevices.com/product/resource/amt10.pdf

**Wiring an encoder**

In the case of MetroMini, connections are soldered.
1. Connect 5V on encoder to 5V on Arduino
2. Connect G on encoder to GND on Arduino
3. Connect A on encoder to some # pin on Arduino; do same for B. These numbers will be used in the code to read signals.

**Coding for an encoder**
In this example, A is connected to pin #2 and B is connected to pin #3.

You can install the Arduino Encoder library (https://www.arduino.cc/reference/en/libraries/encoder/). See example code in the GitHub repository. You pass in pin numbers to the Encoder object constructor, which then allows you to read the encoder position.

You can also write custom code, **as described below**:

Define the pin numbers for A and B connections.
The code works by continually running `loop()`, which checks for a pulse (when pulse A has changed to HIGH). Then it will grab the B signal, the previous A signal, and the current A signal to determine whether the encoder is rotating CCW or CW, and the number of ticks. Variables `counter` and `currentDir` are updated.

There are probably typos.


	// Rotary Encoder Inputs
	#define A 2
	#define B 3

	int counter = 0;
	int currentStateA;
	int lastStateA;
	String currentDir ="";

	void setup() {

		// Set encoder pins as inputs
		pinMode(A, INPUT);
		pinMode(B,INPUT);

		// Setup Serial Monitor (for printing)
		Serial.begin(9600);

		// Read the initial state of A
		lastStateA = digitalRead(A);
	}

	void loop() {
		
		// Read the current state of A
		currentStateA = digitalRead(A);

		// If last and current state of A are different, then pulse occurred
		// React to only 1 state change to avoid double count
		if (currentStateA != lastStateA  && currentStateA == HIGH){

			// If the B state is different than the A state then
			// The encoder is rotating CCW so decrement
			if (digitalRead(B) != currentStateA) {
				counter --;
				currentDir ="CCW";
			} else {
				// Encoder is rotating CW so increment
				counter ++;
				currentDir ="CW";
			}

			// Now currentDir and counter store direction and # of ticks, respectively
			Serial.print("Direction: ");
			Serial.print(currentDir);
			Serial.print(" | Counter: ");
			Serial.println(counter);
		}

		// Remember last A state
		lastStateA = currentStateA;

		// Put in a slight delay to help debounce the reading
		delay(1);
	}

Sources: https://howtomechatronics.com/tutorials/arduino/rotary-encoder-works-use-arduino/ and https://lastminuteengineers.com/rotary-encoder-arduino-tutorial

 