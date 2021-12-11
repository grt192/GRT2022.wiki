## Pfft Air Compressor is Not Turning On
Is the air compressor making zero noise when you enable the robot?
Check Section 4.1 of [this guide](http://www.ctr-electronics.com/PCM%20User's%20Guide.pdf) from CTRE.

## CAN Errors in the DriverStation Log :(
* Check all physical CAN connections (no wires are precariously falling out of the housings, right?)
* Check that the crimped CAN cables are pushed into (like actually pushed into) the ports on the RoboRIO/PDP/PCM
* Check that the crimped CAN cables are in the correct color ports on the RoboRIO/PDP/PCM -- yellow wire to corresponding yellow port; green wire to the corresponding green port
* Run PhoenixTuner and check that the CAN IDs match the corresponding PDP channel number

^ This means "Blink"-ing each motor in the CAN Devices section, and changing the ID number to match the PDP channel if necessary. Check the section on PhoenixTuner for more info (TODO).
* Check CAN wiring against the wiring diagram. Is it daisy-chained correctly? Are CAN cables jumping from component to component in the correct order? (ie. RoboRIO to PCM to daisy-chain to PDP)
* Check each motor controller one-by-one. Start with one controller in the daisy-chain. Edit the ID number if necessary. Add the next controller to the daisy chain. Check again. And so on.

Not sure where this belongs: Sometimes motor controllers won't work if the firmware version is not updated, so update them in Phoenix Tuner!