# Quadrature Encoders
The encoder in question: [AMT102-V](https://www.digikey.com/en/products/detail/cui-devices/AMT102-V/827015)

Its datasheet: https://www.cuidevices.com/product/resource/amt10.pdf
## Wiring an encoder

In the case of MetroMini, connections are soldered. (Someone fact-check me here.)
1. Connect 5V on encoder to 5V on Arduino
2. Connect G on encoder to GND on Arduino
3. Connect A on encoder to some # pin on Arduino; do same for B. These numbers will be used in the code to read signals.

## Coding for an encoder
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