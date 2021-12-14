## Quadrature Encoders
The encoder in question: [AMT102-V](https://www.digikey.com/en/products/detail/cui-devices/AMT102-V/827015)
Its detailed datasheet:
# Wiring an encoder
![pinout connector for AMT102-V](https://files.slack.com/files-pri/T023P5ETH2T-F02QJ9XFZN1/image.png)

In the case of MetroMini, connections are soldered. (Someone fact-check me here.)
1. Connect 5V on encoder to 5V on Arduino
2. Connect G on encoder to GND on Arduino
3. Connect A on encoder to some # pin on Arduino; do same for B. These numbers will be used in the code to read signals.

Now for code:
In this example, A is connected to pin #2 and B is connected to pin #3.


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

		// Remember last CLK state
		lastStateA = currentStateA;

		// Put in a slight delay to help debounce the reading
		delay(1);
	}

Sources: https://howtomechatronics.com/tutorials/arduino/rotary-encoder-works-use-arduino/ and https://lastminuteengineers.com/rotary-encoder-arduino-tutorial