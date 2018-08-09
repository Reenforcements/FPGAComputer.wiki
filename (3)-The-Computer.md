This section describes the finished computer and how to use it.

---

# Processor

## Features

- MIPS I
- 8.3 Mhz
- 64512 bytes of RAM 
- PS/2 keyboard input
- 64x64 RGB LED matrix with 6 bit color
- Swappable VRAM buffers
- Millisecond and microsecond hardware counters
- 8 GPIO pins

## Description

The processor is based off the R2000. The R2000 is an old processor (about 30 years old to date.) It ran an instruction set called **MIPS I**. This instruction set was chosen for its simplicity, but also the availability of a compiler. This way, programs could be written in C and compiled instead of being written in more tedious assembly. It turns out there's a cross compiler toolchain available on Ubuntu called **gcc-mips-linux-gnu** that can be installed with `sudo apt-get install gcc-mips-linux-gnu`. This provides a C compiler that can be used to produce executables that run on a MIPS processor. Because my processor is slightly different, I didn't have the same amount of RAM as the original R2000. For this reason, I had to change the compiler's linker script to make the program compatible. My processor's reserved memory ends at memory address 0x400, unlike a regular MIPS processor's, which ends at 0x40000. I also had to pass certain flags to the compiler exclude default libraries that were causing the program not to run correctly. These flags were `-nodefaultlibs -nostdlib`.

The processor's clock speed was mostly determined by the max speed of the `LPM_DIVIDE` module. Division takes a long time and is by far the longest circuit path in the whole processor. I figured out I could speed things up a little by pipelining the division once. This was perfectly ok, because we won't be reading the result of the division until at least one cycle later anyways from the `LO` register.

For keyboard input, scan codes are read from the PS/2 keyboard according to the PS/2 protocol. A scan code is what the keyboard sends to tell the computer what key was pressed. The scan code will be prefixed with other information if the key was released instead of pressed or the key is in the extended range of the keyboard. Only a certain subset of scan codes are supported. Each scan code is mapped to an ascii value. For example, if the "a" key is pressed, a "1" will be placed in memory at the location of the ascii value for "a". The ascii value for "a" is 97, so if the a key is currently being pressed, there will be a "1" at memory address 97. If the "a" key is not pressed, memory addres 97 will contain a "0". This makes it easy to check if a certain key is being pressed while programming. For the keys that don't have ascii values, such as shift or the arrow keys, ascii values are assigned to them. A list of supported keys can be found in the `PS2KeyboardMemory.sv` file.

The processor has built in support for a 64x64 RGB LED matrix. Graphics can be displayed on the matrix by writing to the VRAM buffer. Each pixel on the matrix is stored as one byte in the following format: `{XX, RR, GG, BB}`. This gives 2^6 or 64 different colors total. The X's are unused bits. The processor also features dual swappable VRAM's. This allows you to write to the VRAM without having to worry about image tearing or flickering. When the next frame is ready, the buffers can be swapped. Please see the memory map below on how to swap the buffers.

For timing things such as games or animations, the processor has two built in 32 bit counters. One counts the number of milliseconds since last reset, and the other counts the number of microseconds since last reset.

8 GPIO pins are available. Each one can be set to be an input or an output. The `ALTIOBUF` module was used to create these. For information on how to read/write GPIO, please see the memory map below.


