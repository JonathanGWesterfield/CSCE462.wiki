# CSCE 462 Project: The AutoSpiel
Team Members: Jonathan Westerfield, Alejandra Sandoval, and Kenneth Obkirchner
# Objective
The AutoSpiel is a self playing glockenspiel. To use, you will stick a USB loaded with MIDI (.mid) files and the AutoSpiel will read and play the files automatically on the glockenspiel. 

![{Image Glockenspiel}](http://encoreyouthmusic.com/wp-content/uploads/2016/02/glockenspiel-1050x539.jpg?i=13951)

# What makes this unique
The AutoSpiel will not need to be hard coded with certain songs to play. It will read from the USB stick, convert the MIDI file to useable data and play music. Also, the AutoSpiel is designed to be removable. It can be attached to any glockenspiel (that has the correct number of keys) and play music.

# Materials Needed
* Raspberry Pi to convert the MIDI files to more readily readable json files
* Solenoids to strike each key (x32)
* Medium Density Fibreboard (MDF) to hold the solenoids in place
* Wires
* BJT Transistors (TIP120 Darlington Transistors) (x32)
* UBW32 Microcontroller (to activate the solenoids)
* Aluminum bars for rigidity
* Headers for the microcontroller to the PCB
* Printed Circuit Board (to simplify wiring)
* 12v and 5v power supply

# Costs of Each Component
|          Part         	| Quantities     	| Part Unit Cost 	| Part Total Cost 	|
|:---------------------:	|----------------	|----------------	|-----------------	|
| Solenoids             	| 32             	| $2.60          	| $83.20          	|
| BJT Transistors       	| 32             	| $3.79 (x10)    	| ~$16.00         	|
| UBW32 Microcontroller 	| 1              	| $40            	| $40             	|
| MDF                   	| 1 2x8ft board  	| FREE           	| $0              	|
| Aluminum Braces       	| 1 1/2x36in bar 	| $3.44          	| $4.00           	|
| Solder Wire           	| 2 rolls        	| $7.29          	| $14.58          	|
| 18 Gauge Wire         	| 100 ft         	| $18.99         	| $19.00          	|
| PCB From FEDC         | 1 PCB                 | $50                   | $50                   |
| Header Pins           | 2x40 pins             | $1.50                 | $3.00                 |
| 300 Watt Power Supply | 1                     | FREE                  | $0                     |

# Total Cost of all Components: $229.78

# How it will be built
1. MDF will be used to build a brace that attaches to the glockenspiel and holds the solenoids in place.
2. Circuit board will be designed in Eagle and fabricated at the Fischer Engineering and Design center in the Zachary Building.
    * Circuit board will contain UBW32 Microcontroller as well as all of the transistors and wiring for the project.
    * If board cannot be fabricated at FEDC, a single layer PCB can be built from a copper plate and etched with ferric chloride acid.
3. Solenoids will be attached to the brace and wired up to the circuit board.
4. Power supply (it is a computer power supply with a 12v and 5v rail) will supply power to the UBW32, Raspberry Pi, and the solenoids.
5. Raspberry Pi will be connected to the UBW32 which will then be connected to the transistors which determine whether a solenoid gets power to play a note

# Software that needs to be written
1. Need to get all of the MIDI files from the USB and keep them in a list to store them for playing (making sure that the files on the USB are valid MIDI files).
2. MIDI to JSON converter will be written to translate the MIDI files in to something more reasonable (contains the times the notes will be played down to the microsecond).
3. Serial communications routine will be written to send the relevant JSON data to the UBW32 Microcontroller.
4. Microcontroller software will be written in C. Will take the timestamps from the JSON folder and generate interrupts for when each note should be played. For each interrupt, the specified note will send a signal to correct pin to play the sound on the glockenspiel.
