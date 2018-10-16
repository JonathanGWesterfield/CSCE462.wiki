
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