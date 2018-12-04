
# How it will be built
1. MDF will be used to build a brace that attaches to the glockenspiel and holds the solenoids in place.
2. Circuit board will be designed in Eagle and fabricated at the Fischer Engineering and Design center in the Zachary Building.
    * Circuit board will contain UBW32 Microcontroller as well as all of the transistors and wiring for the project.
    * If board cannot be fabricated at FEDC, a single layer PCB can be built from a copper plate and etched with ferric chloride acid.
3. Solenoids will be attached to the brace and wired up to the circuit board.
4. Power supply (it is a computer power supply with a 12v and 5v rail) will supply power to the UBW32, Raspberry Pi, and the solenoids.
5. 3 Buttons (for pause/play, skip, and replay) will be wired into the RPi
5. Raspberry Pi will be connected to the UBW32 which will then be connected to the transistors which determine whether a solenoid gets power to play a note

# Software that needs to be written
1. Need to get all of the MIDI files from the USB and keep them in a list to store them for playing (making sure that the files on the USB are valid MIDI files).
2. MIDI to JSON converter will be written to translate the MIDI files in to something more reasonable (contains the times the notes will be played down to the microsecond).
3. Serial communications routine will be written to send the relevant JSON data to the UBW32 Microcontroller.
4. Microcontroller software will be written in C. Will take the timestamps from the JSON folder and generate interrupts for when each note should be played. For each interrupt, the specified note will send a signal to correct pin to play the sound on the glockenspiel.

# Task Delegation
* Alejandra
    * MIDI file handler from the USB stick and making sure the MIDI files are valid (Python)
    * MIDI converter. Will convert the MIDI file to a more meaningful format (Javascript)
    * Serial communications between the RPi and UBW32 (Python or C/C++)
        * Will also implement interrupt system to handle skip and replay functionality (from the RPi side)
* Kenneth Obkirchner
    * Microcontroller (C/C++)
    * Will be using the input data stream from the RPi in order to activate the solenoids at the correct time
    * Will handle interrupts if pause/play button is hit
* Jonathan Westerfield
    * Printed Circuit Board Designer. Will design the PCB design in order to simplify the system wiring
    * Builder. Will build the physical unit
    * Project Manager

# Deviations

### There were a number of deviations of our project from what was initially defined in the project proposal. The differences are as follows:
* Music File Handling Changes
    * Will not convert from MIDI to JSON
        * Can do this online at tone.js [here](https://tonejs.github.io/MidiConvert/)
    * Will just upload the converted JSON's to the RPi
* Microcontroller Change
    * Changed from the UBW32 to the Nu32 Controller
    * UBW32 had no documentation but Nu32 had an entire textbook 
    * Same microprocessor (PIC32)
* Solenoid Circuit Changes
    * Needed to purchase resistors and diodes
    * Circuit changed in order to protect Nu32 from power surges 
    * Solenoids are inductors that store charge and would burn out the microcontroller without the circuit change
    * Diode is a flyback diode that allows power to dissipate safely
    * Resistor is put between controller and solenoid as further flyback protection
        * Prevents the microcontroller from overcurrent draw
        * Based on the beta value of the transistor, the current of the base will be around 30-50 times less than the current of the collector (which the solenoid draws 1.5 A) 
        * This prevents the transistor from pulling too much current from the microcontroller which can only handle about a maximum of 40 mA for all GPIO
    * References for the solenoid circuit can be found here and here:
        * [Overly Complicated Article](https://www.electronicdesign.com/analog/what-s-all-solenoid-driver-stuff-anyhow)
        * [The One We Actually Used](https://www.bc-robotics.com/tutorials/controlling-a-solenoid-valve-with-arduino/)
* Extra parts for power circuit board
    * Molex power connector to connect power supply to the board safely
    * Toggle switch to safely and easily turn the power supply
    * Motherboard headers to allow for removal of the Nu32 to ease microcontroller debugging
* LCD screen added
    * Displays the song that is playing
    * Is free 
    * Soldered to a prototype board along with the switches
    * Prototype board was also free

