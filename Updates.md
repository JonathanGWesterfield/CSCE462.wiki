# Project Updates
### Project will be updated weekly during checkpoint meetings

## 11/7/18
* Board Schematics have been finished and sent to fabrication center
* File handler has been written and has button functionality (needs button debouncing)
* Nu32 controller has arrived
* Control board is built
    * Has pause/play, skip, and rewind buttons
    * Has LCD screen to display what song is playing

## 11/14/18
* Tested that control board works with the file handler (for the buttons)
* Nu32 controller is broken due to poor construction
    - It was defective and the mini usb port came off along with the contact pads for the data connections
    - We were unable to fix it due to the contact pads coming off
* Purchased a new Nu32 microcontroller
* Circuit board has been fabricated
    - Need to start attaching components (resistors, diodes transistors, etc) to the board
* Extract information from .JSON file
    - Written in Python 3
    - List format: [C4, .56, D3, .87, F4,.89,...]

## 11/20/18
* Inserted all parts (transistors, resistors, diodes and sockets) onto the PCB
    - Tested a note on the board to see if it worked
* Added the LCD screen and functionality to display the name of the song playing
* All solenoids have been attached to the bracket
* Serial Communications have been started
* Developed a C program that accurately pulses 16 NU32 pins by using note and time arrays.

## 11/27/18
* Silent Night midi file song created for glockenspiel
* Changed file handler code
    - Reads JSON
    - Checks what notes that are played at the same time and construct new note identification
    - Construct time into a NU32 time counter type
* Circuit board connected to solenoids
* Solenoids wires have been organized and bundled 
* Circuit board was tested and repaired
    - TAMU Fischer EDC board was very poor quality
    - Board didn't function properly due to mistakes in fabrication
    - Multiple notes didn't work
    - Board was troubleshooted
    - All notes now work and is ready for microcontroller

## 12/2/18
* PROJECT COMPLETE
* Can send music from RPi to Nu32 
* Can play music
* Can pause/play, skip and rewind songs
* Made Demo video
* Completed demo paperwork
* Cleaned up wires to make it more presentable
* Uploaded 3 test songs to demo
* Programmed the AutoSpiel to play the Windows XP startup theme on startup to indicate it is ready to play

