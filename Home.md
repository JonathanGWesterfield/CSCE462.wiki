# CSCE 462 Project: The AutoSpiel
Team Members: Jonathan Westerfield, Alejandra Sandoval, and Kenneth Obkirchner
# Objective
The AutoSpiel is a self playing glockenspiel. To use, you will stick a USB loaded with MIDI (.mid) files and the AutoSpiel will read and play the files automatically on the glockenspiel. 

![{Image Glockenspiel}](https://www.google.com/url?sa=i&rct=j&q=&esrc=s&source=images&cd=&cad=rja&uact=8&ved=2ahUKEwiS8vSFtIneAhUr1oMKHV_zDUYQjRx6BAgBEAU&url=http%3A%2F%2Fencoreyouthmusic.com%2Fglockenspiel%2F&psig=AOvVaw1xZjbN8b-B86DwL-9Q5Ir5&ust=1539725883766055)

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
| Header Pins           | 2x40 pins             | $1.50                 | $3.00

# Total Cost of all Components: $229.78
