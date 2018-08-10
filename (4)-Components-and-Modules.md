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

Another thing I did to improve reliability was to add synchronization registers to the RX input line. This helped with preventing metastability when reading the value of the line.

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

-  Writeback connections for using the ALU result immediately in the next clock cycle.
- External memory control. Used by the SerialCommandProcessor module for reading/writing Memory externally.
- LED matrix control. Drives the LED matrix display.
- Swappable LED matrix buffers. Allows rendering in an offscreen buffer until ready to display. Buffers can then be swapped by writing to a matrix control register.
- Keyboard communication and keyboard memory.
- Special registers such a millisecond counter, a microsecond counter, seven segment display register, PC start address register, and GPIO control registers.

[![A simplified diagram of the processor.](https://github.com/Reenforcements/FPGAComputer/blob/master/Media/ProcessorSimplified.png?raw=true)](https://github.com/Reenforcements/FPGAComputer/blob/master/Media/ProcessorSimplified.png?raw=true)

###### A simplified diagram of the processor (click for full size.) Arrows that appear out of nowhere and lead into the various modules are control lines. These are set by the Control module. The colored blocks show where pipelining registers are located.

The processor was built to be compatible with the R2000's instruction set, MIPS I. I chose MIPS I with the ultimate goal of being able to compile C to run on the processor. C is much easier to work with than assembly or even machine code. By complying with the MIPS I instruction set, I'm able to use a C compiler when writing my programs. There were some problems I ran into along the way when trying to make model my processor after the R2000.

The first problem I found was that most of the diagrams for a MIPS I processor that you'd find online are incorrect. The actual R2000 had less pipelining and more writeback circuitry than the diagrams would lead you to beleive. First, the branch module needs to execute in the same pipeline stage as the ALU. The second thing the diagrams omit is the writeback circuitry for immediately using an ALU result before it gets written back to the register file.

The second has to do with pipelining. Originally, the processor was not pipelined. This actually introduced problems with running compiled code. The compiler not only assumes the processor is pipelined, it relies on the processor being pipelined. This is evident in tasks such as division. When you do division in C and compile it down to assembly, you get something that looks like this:

```
 558:	15400002 	bnez	t2,564 <first+0x148>
 55c:	010a001a 	div	zero,t0,t2
 560:	0007000d 	break	0x7
 564:	2401ffff 	li	at,-1
 568:	15410004 	bne	t2,at,57c <first+0x160>
 56c:	3c018000 	lui	at,0x8000
 570:	15010002 	bne	t0,at,57c <first+0x160>
 574:	00000000 	nop
 578:	0006000d 	break	0x6
 57c:	00004012 	mflo	t0
 580:	00008012 	mflo	s0
 584:	00008810 	mfhi	s1
```

To avoid using the result of a division by zero, the compiler performs a "branch if not equal to zero" command. It _then_ performs the division command. If the processor isn't pipelined, the branch would immediately take effect and the division would never even take place. With proper pipelining, the processor has something called a branch delay slot. This means that the processor has time to perform one more command before the branch actually takes effect. Here, the compiler relies on this branch delay slot. If the division isn't by zero, the processor will branch ahead and use the division that was performed in the branch delay slot. Before pipelining, this code did not run correctly on the processor.

## PC.sv

This modules handles the program counter. Its a very short module. By default, the PC starts at 1024 on reset. This can be changed by writing to the PC reset address register in the processor. The PC will take on the contents of this register upon reset. This is needed to change the start address to match the entry point of an uploaded executable.

## Control.sv

This module handles all the control lines in the processor. It changes the control lines based on the current instruction fed into it. The control lines in the simplified processor diagram are the arrows that appear out of nowhere and connect to the various modules.

## RegisterFile.sv

This module stores the contents of the 32 registers. Regsiter values can be read and written. If the value of a register is being read at the same time as it is being written, the read value will automatically be set to the value being written.

## ALU.sv

This module performs all the math operations. In addition, it also performs math that aids in the operation of other modules. For reading/writing memory, it adds the address and the address offset together to form the address that will be accessed. It also handles subtracting one value from another for the Branch module. This allows for branching when one value is equal, less than, greater than, etc.

## Memory.sv

This module is used for several different memories. For this reason, it can be instantiated with a variable amount of storage through a parameter. Internally, it uses an `ALTSYNCRAM` component instantiated with Quartus's Megafunction Wizard. The Memory module supports reading and writing bytes, halfwords, and words. It also supports the odd reading/writing commands "load word left", "load word right", "store word left", and "store word right".

The first instantiated memory in the processor is the general memory. This is where the current program and its associated data resides while it's running. The memory stores up to 64512 bytes of data.

Two more memories are also instantiated. These memories are smaller and are used for the swappable VRAM buffers. By instantiating smaller versions of the Memory module, all the store and load commands that the regular memory can perform are also available when reading/writing to VRAM.

## Branch.sv

This module handles branching. It produces the next address for the PC based on a number of different inputs.

## LEDDisplay.sv

This module drives the LED matrix display. 

The LED matrix has a 1/32 scan rate, which means only 1/32 of the pixels can be on at once. This means only two rows (or 64 of the LEDS) can be ON at any given time. In order to display images on the whole display, the driver module pulses each row of LEDs on in succession according to the data stored in the VRAM buffer. This is done so quickly that our eyes can't perceive the LEDs flickering and instead see a steady image on the display. The LEDDisplay module accomplishes this very well.

## PS2Keyboard.sv

This module handles PS/2 communication with the PS/2 keyboard.

The PS/2 protocol is nearly identical to RS232 serial. The major difference I found is that PS/2 is a _synchronous_ protcol, which means it runs on a clock. This is unlike RS232, which is asynchronous and doesn't use a clock. The other difference is that PS/2 has a parity bit, which is to provide a form of error checking. This parity bit is ignored in my PS/2 receiver implementation. To aid in reliability and prevent metastability, the inputs from the PS/2 keyboard are sent through synchronization registers before they are used.

When a key on a PS/2 keyboard is pressed, it sends out something called a scan code. A scan code is usually a single byte. This tells the computer that it's connected to what key was pressed. The scan code can be prefixed with other data too. If the scan code is prefixed with the byte "F0", this means that the key that corresponds with the received scan code was _released_. The scan code can also be prefixed with "E0", which means that the key is part of the extended range of the keyboard. The scan codes that this module outputs are fed into the PS2KeyboardMemory module described below.

## PS2KeyboardMemory.sv

The PS2KeyboardMemory module takes the scan codes from the PS2Keyboard module and maps them to a special portion of memory based on the ascii value of the key pressed. Only a certain subset of keys are supported. This subset is listed by the `AsciiCode` enum near the top in the module file.

If a key is currently being pressed, reading the byte stored at the location of the ASCII value of the key will return a "1". Otherwise, if the key is not pressed, it will return a "0". For example, if the "a" key is pressed ("a" has an ASCII value of 97), reading the byte stored at memory address "97" will return a "1". If the "a" key is not pressed, memory address "97" will return "0".

Certain keys do not have ASCII values associated with them, such as the shift keys or the arrow keys. These keys were assigned ASCII values so their values could be read using the same addressing scheme.

## GPIO

There isn't actually a module for GPIO. GPIO is just integrated into the Processor module. It uses an `ALTIOBUF` module generated with the Megafunction Wizard to handle inputs and outputs. For information on how to use the GPIO, please see the memory map in the section "(3) The Computer".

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
