This section lists the various SystemVerilog modules, what they do, and how they work.

---

# Processor Modules

These modules are the ones that get synthesized and are integrated into the processor.

---

## Main.sv

This is the top level module. It ties everything together. 

- Contains the Processor, RS232, and SerialCommandProcessor modules.
- Slows the clock from 50Mhz to 8.3Mhz.

## RS232.sv

This module handles UART serial communication. The module can take single bytes to send and it outputs single bytes as it receives them. The format it expects is 8 bits, no parity, and one stop bit.

I had a lot of trouble with this module. The module kept getting out of sync from the signals my laptop was sending. I think this was caused by one of two things: My first guess stems from the fact that **two different clocks never run at the exact same rate.** This might've caused the clocks to "drift" out of sync from one another over time. The solution was to restart the FPGA's counter every time it received a START bit. This limited the drift to such a small amount that it never caused data transmission loss. The other potential issue was me assuming the length of a STOP bit. I assumed it would be the same length as any other bit, but that might not have been the case.

## SerialCommandProcessor.sv

This module interprets the data received by the RS232 module in the form of different commands. These commands can be initiated by using the `communication.py` python script. These are the commands available to use and what they do:

- `NOP` - This command does nothing.
- `INFO` - This command sends back an info string about the processor.
- `FORCE_RST_LOW` - This puts the computer into a reset state. The processor will not run in this state. Memory contents can still be freely modified through serial commands in this state.
- `FORCE_RST_HIGH` - This puts the computer into a run state. This command is used after uploading a program to make the processor run.
- `UPLOAD` - This command takes a start address, an end address, and an array of 32 bit words. It will place the array of words into memory between the start and stop addresses. This is how programs are uplaoded to the computer.
- `DOWNLOAD` - This command takes a start address and an end address. It will send back the entire memory contents between the start and end addresses. This is how the `uploadProgram.py` script verifies that the program uploaded correctly.

## Processor.sv

This module ties all the smaller modules together that make up the processor:

- PC.sv
- Control.sv
- RegisterFile.sv
- ALU.sv
- Branch.sv
- Memory.sv

In addition, the Processor module also provides a number of other functionalities through extra connections and modules:

- External memory control
- LED matrix control

[![A simplified diagram of the processor.](https://github.com/Reenforcements/FPGAComputer/blob/master/Media/ProcessorSimplified.png?raw=true)](https://github.com/Reenforcements/FPGAComputer/blob/master/Media/ProcessorSimplified.png?raw=true)

###### A simplified diagram of the processor. Click for full size. Arrows that appear out of nowhere and lead into the various modules are control lines. These are set by the Control module. The colored blocks show where pipelining registers are located.

## PC.sv

## Control.sv

## RegisterFile.sv

## ALU.sv

## Memory.sv

## Branch.sv

## LEDDisplay.sv

## PS2Keyboard.sv

## PS2KeyboardMemory.sv

## GPIO

# Test Modules

These modules are designed to test the module they're named after ("TB" stands for "test bench".)

- ALU_TB.sv
- Branch_TB.sv
- Control_TB.sv
- LEDDisplay_TB.sv
- Main_TV.sv
- Memory_TB.sv
- PC_TB.sv
- Processor_TB.sv
- PS2Keyboard_TB.sv
- PS2KeyboardMemory_TB.sv
- RegisterFile_TB.sv
- RS232_TB.sv
