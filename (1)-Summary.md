# FPGA Computer


## What is this?

This is a project I built for my Undergraduate Summer Scholarship at Miami University. The project development took place over summer 2018. I'd like to thank my professors who supervised the project:

- Yamuna Rajasekhar, Ph. D.
- AKM Jahangir Alam Majumder, Ph. D.

## Project Goals

These were the original goals of the project:

##### Basic Project Goals:

- Implement a MIPS I compatible microprocessor on the DE2-115 FPGA.
	- One of the goals is to be able to run compiled C code on the processor, so an existing ISA was chosen as opposed to creating a new one.
- Interface an LED matrix display with the processor.
- Interface with the DE2-115’s onboard SD card reader.
- Implement basic GPIO support.

##### Additional Features (which may be explored as time permits):

- Write a substantial and useful C program to test the hardware’s capabilities
	- This could be anything from a small game like Tetris to a simple word processor.
- Designing and 3D printing an enclosure, which will house the display, FPGA, and accompanying hardware.
- Extend the processor to support audio output through the DE2-115's onboard audio chip.
- Extend the processor to support a PS2 keyboard.
- Write a simple command prompt to allow different programs to be run by the user.
- Create C libraries to allow easy usage of the display, keyboard input, and audio capabilities.

## Note on Time Spent

I'm including a note here to be fair to future USS students. I was given 9 weeks to work on this project with 3 weeks of break. **In addition to working during the 9 weeks given, I ended up working for most of the 3 week break and even worked many times on weekends. I am very dedicated to my work and tend to push very hard. Please do not expect a project outcome similar to this unless similar time, work, and dedication are put in.** I worked way harder than I was expected to, and it would be unfair to future students if I didn't mention this.

## Finished Project Features

Here's the list of features I ended up implementing:

- Created a **8.3Mhz, MIPS I compatible processor** based off the R2000 processor on the DE2-115 FPGA.
	- Supports the full MIPS I instruction set.
	- 8 GPIO pins controlled by GPIO registers.
	- Created millisecond and microsecond hardware counters readable from software.
	- Seven segment display register for displaying 32 bit words on the DE2-115's seven segment displays.
- Implemented an **RS232 UART** to send and receive bytes.
- Implemented a **serial command module** to receive and perform commands. These commands can be performed on the processor using the `communication.py` python script:
	- Return an info string from the processor.
	- Force the processor's reset into a LOW state so it doesn't run.
	- Upload an arbitrary number of words of data to the processor's memory between two given memory locations.
	- Download an arbitrary number of words of data from the processor's memory between two given memory locations.
	- Force the processor's reset into a HIGH state so it runs.
- Implemented a **PS/2 keyboard** module to read scan codes from a keyboard.
- Implemented a **keyboard memory module** to interpret a subset of scan codes. Scan codes are converted and stored under their ASCII value in a reserved section of memory for easy access.
- Implemented a driver for a **64x64 RGB LED matrix display**.
	- Each pixel uses 6 bits, giving the programmer 64 different colors to work with.
- Implemented a **swappable video RAM** system so graphics could be rendered into offscreen memory and then swapped.
- **Found a compatible MIPS C compiler** and modified the linker scripts to make output compatible with this processor.

For more details, please see section (3) "The Computer".

## Directories and Important Files

These are the important directories/files in the project:

### Files

- **log.md** - This file contains a day to day log that I kept on progress I was making, problems I ran into, and solutions I discovered. I highly recommend keeping a log file. It makes keeping track of things and writing a report at the end much easier.
- **notes.md** - This file contains research notes on anything related to the project that I was learning about.

### Directories

- **Communication** - This directory contains scripts for running commands on the processor through RS232 serial.
- **HDL** - This directory contains all the SystemVerilog that gets synthesized and uploaded to the FPGA.
- **Media** - This directory contains pictures used in the Wiki.
- **ModelSimTestData** - This directory contains test benches for testing the modules in the HDL directory and also contains scripts for generating test data used by the test benches. 
- **Planning** - This directory contains files related to planning out the processor.
- **Quartus** - This directory contains the main Quartus project.
- **Software** - This directory contains sample C programs that can be compiled and then uploaded to the processor.

## Acknowledgements

I'd like to acknowledge the following people, companies, and software for helping me along the way:

- Yamuna Rajasekhar, Ph. D.
- AKM Jahangir Alam Majumder, Ph. D.
- Intel/Altera
- mips-linux-gnu-gcc
- Python packages:
	- pySerial
	- pyelftools
	- numpy
	- Pillow


