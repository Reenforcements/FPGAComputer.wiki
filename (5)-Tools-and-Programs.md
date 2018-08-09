This section describes the various programs I wrote along the way.

---

# Python Tools

These are programs that I wrote to make development practical/more efficient.

## communicate.py
**Requires pyelftools, pySerial**

This program communicates with the serial command module on the processor. Its used to accomplish the following tasks:

- Read an info string from the processor.
- Force the reset of the processor to a LOW state.
- Force the reset of the processor to a HIGH state.
- Upload an arbitrary number of words of data to an arbitrary place in memory.
- Download an arbitrary number of words of data from an arbitrary place in memory.

This program was extremely useful for debugging a variety of things.

## uploadProgram.py
**Requires pyelftools, pySerial**

This program uses the commands in the `communicate.py` program to upload a compiled ELF to the processor.

It first reads the contents of the given ELF file and makes a memory map. It writes this memory map to a file called `memoryHex.txt`. This file contains the entire memory contents to be uploaded separated into 4 byte words each on their own line. Then uploads the `FORCE_RST_LOW` command to the processor, which puts it in a reset state. The processor's memory runs off a separate clock and reset line, which allows it to keep running while the processor is in a reset state. This allows us to keep the processor "paused" while we manipulate the memory. Next, the `INFO` command is sent to the processor, which causes it to send the info string which is displayed for the user. Next, the program is uploaded using the `UPLOAD` command and then immediately downloaded using the `DOWNLOAD` command. The downloaded program is compared with the uploaded program to ensure that the program uploaded successfully. The entry point of the ELF is then written to the PC reset address register. This makes the program counter start at the specified address when the processor goes out of the reset state. Finally, the `FORCE_RST_HIGH` command is given, which causes the processor to come out of the reset state and run.

## ALU.py

This program generates test data for the ALU. The test data contains inputs for the ALU, control line settings, and the expected outputs. It creates a text file with each data set on its own line. I then read each line into ModelSim using `$memreadb`. This allowed me to test the ALU before the rest of the processor was completed.

## stringToVerilog.py

This program converts a string to a Verilog array of 32 bit values. This program was necessary because Verilog doesn't support strings natively, but I needed a string for my `INFO` command to return.

## textGet.py
**Requires pyelftools*

This program gets the text section of a compiled ELF.

## verifyCodes.py

This program outputs all the OP codes and funct codes for all the commands in MIPS I.

## convertImageToHex.py
**Requires Pillow**

This program converts a png image into a hex text file that can be directly uploaded to VRAM using `communicate.py`.


# C Programs for the Processor

These are programs that I wrote to run on the finished processor.

## KeyboardSevenSeg

This program tests the seven segment display and the keyboard. The description for this program was taken from the top of the c file.

```
Increment a counter once when the up arrow is pressed.
Decrement a counter once when the down arrow is press.
Increment/decrement the counter as long as the right/left arrow key is held.
Press r to reset the counter.

Display the counter on the first four digits of the 7 segment display.
Display which keys are pressed on the last four digits. 
The letters A, B, C, D are assigned to each key.
```

## DisplayTest

This program tests the computer's LED matrix. It displays a sequence of test images on the display in a loop. If an arrow key is pressed, the program switches to displaying a solid colored background with a small square on the screen. The square will change colors every second. If the arrow keys are pressed, the square will move around the screen. If the "h" key is held, the buffer won't be cleared as the square moves and you can "draw" things on the screen.
