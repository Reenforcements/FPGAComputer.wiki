This section describes the finished computer and how to use it.

---

# Processor

## Features

- MIPS I
- Serial commands
- 8.3 Mhz
- 64512 bytes of RAM 
- PS/2 keyboard input
- 64x64 RGB LED matrix with 6 bit color
- Swappable VRAM buffers
- Millisecond and microsecond hardware counters
- 8 GPIO pins

## Description

### MIPS I

The processor is based off the R2000. The R2000 is an old processor (about 30 years old to date.) It ran an instruction set called **MIPS I**. This instruction set was chosen for its simplicity, but also the availability of a compiler. This way, programs could be written in C and compiled instead of being written in more tedious assembly. It turns out there's a cross compiler toolchain available on Ubuntu called **gcc-mips-linux-gnu** that can be installed with `sudo apt-get install gcc-mips-linux-gnu`. This provides a C compiler that can be used to produce executables that run on a MIPS processor. Because my processor is slightly different, I didn't have the same amount of RAM as the original R2000. For this reason, I had to change the compiler's linker script to make the program compatible. My processor's reserved memory ends at memory address 0x400, unlike a regular MIPS processor's, which ends at 0x40000. I also had to pass certain flags to the compiler exclude default libraries that were causing the program not to run correctly. These flags were `-nodefaultlibs -nostdlib`.

### Serial Commands

The processor has a built in serial command processor running at 250kbps. This command processor can be interacted with using the `communication.py` and `uploadProgram.py` python programs. These programs allow for the following:

- Uploading a program
- Downloading a program (to verify that the upload succeeded)
- Reading arbitrary words from memory
- Writing arbitrary words from memory
- Reading/writing special registers

In addition to the above features, a serial route was chosen as opposed to memory initialization files (MIF files) in Quartus for speed. MIF files would make testing programs much slower. In addition to uploading programs


### Clock Frequency

The processor's clock speed was mostly determined by the max speed of the `LPM_DIVIDE` module. Division takes a long time and is by far the longest circuit path in the whole processor. I figured out I could speed things up a little by pipelining the division once. This was perfectly ok, because we won't be reading the result of the division until at least one cycle later anyways from the `LO` register.

### PS/2 Keyboard

For keyboard input, scan codes are read from the PS/2 keyboard according to the PS/2 protocol. A scan code is what the keyboard sends to tell the computer what key was pressed. The scan code will be prefixed with other information if the key was released instead of pressed or the key is in the extended range of the keyboard. Only a certain subset of scan codes are supported. Each scan code is mapped to an ascii value. For example, if the "a" key is pressed, a "1" will be placed in memory at the location of the ascii value for "a". The ascii value for "a" is 97, so if the a key is currently being pressed, there will be a "1" at memory address 97. If the "a" key is not pressed, memory addres 97 will contain a "0". This makes it easy to check if a certain key is being pressed while programming. For the keys that don't have ascii values, such as shift or the arrow keys, ascii values are assigned to them. A list of supported keys can be found in the `PS2KeyboardMemory.sv` file.

### LED Matrix and Swappable VRAM Buffers

The processor has built in support for a 64x64 RGB LED matrix. Graphics can be displayed on the matrix by writing to the VRAM buffer. Each pixel on the matrix is stored as one byte in the following format: `{XX, RR, GG, BB}`. This gives 2^6 or 64 different colors total. The X's are unused bits. The processor also features dual swappable VRAM's. This allows you to write to the VRAM without having to worry about image tearing or flickering. When the next frame is ready, the buffers can be swapped. Please see the memory map below on how to swap the buffers.

### Hardware Counters

For timing things such as games or animations, the processor has two built in 32 bit counters. One counts the number of milliseconds since last reset, and the other counts the number of microseconds since last reset.

8 GPIO pins are available. Each one can be set to be an input or an output. The `ALTIOBUF` module was used to create these. For information on how to read/write GPIO, please see the memory map below.

## Memory Map

In addition to the 64512 bytes of RAM, the processor has two sections of memory with special purposes. The memory from 0 to 1023 contains key press information and special registers. The memory from 65536 to 69632 contains one of the VRAM buffers (the one currently offscreen.) Below is a map of the entire memory and what the different locations do. All addresses are in decimal notation.

| Address | Name | Description |
| ------- | ---- | ----------- |
|0 - 254|Keyboard memory|This location stores which keys are currently pressed on the keyboard. Not all keys are supported. If a key is pressed, a "1" will be stored at location of the ascii value of the key. For example, if the "b" key is pressed ("b" has an ascii value of "98"), the value at memory address "98" will be "1". When the "b" key is released, the value at memory address "98" will be "0".|
|255|Seven segment display|A 32 bit word can be written to this location and it will be displayed on the DE2-115's seven segment display.|
|259|PC reset address| This location stores the address that the program counter will use when the processor leaves the reset state. Its used by the `uploadProgram.py` program to start the processor at the entry point of the uploaded program.|
|263| PC| This address stores the value of the program counter. This register is read only.|
|267|Millisecond counter|This register holds the number of milliseconds since the processor was reset.|
|271|Microsecond counter|This register holds the number of microseconds since the processor was reset.|
|275|Matrix settings| This register contains settings for the LED Matrix. Currently there is only one setting, and it controls the swapping of the VRAMs. If you want to swap VRAMs, write a "1" to this register. **NOTE:** The VRAMs don't actually swap until this register goes zero again. You should not write to VRAM until this register goes back to zero. If you write before this register changes back to zero, you will still be writing to what's being displayed onscreen. This will cause flickering in your graphics!|
|279|GPIO modes| This register is 8 bits and controls the modes of the 8 GPIO pins. If a bit is set to "1", the corresponding GPIO will be an output. If a bit is set to "0", the corresponding GPIO will be an input.|
|283|GPIO outputs| This is an 8 bit register and controls the pins that are set as outputs.|
| 1024  - 65535 | General RAM | This is the region of memory that's just general RAM. Its used to store the currently running program and data on the stack. |
| 65536 - 69632 | VRAM | This region is the currently offscreen VRAM. There are two VRAMS in the processor. The one that is offscreen can always be accessed here. You write to this VRAM to prepare the next frame to be displayed. When the frame is ready to be displayed, the VRAMs can be swapped using the "Matrix settings" register. |


# Programming the Computer

In order to program the computer, you'll need the following things:

- A DE2-115 FPGA (with the compiled design uploaded.)
- A USB to RS232 serial cable.
- Ubuntu 16 with the gcc-mips-linux-gnu toolchain installed. It can be installed with `sudo apt-get install gcc-mips-linux-gnu` from the terminal.
- A copy of the directory "StarterProgram" in the "Software" directory (this copy will be your program!)

You can start programming using the starter program as a stub. When you're ready to test:

- Compile your program by running `./compileAndOutput` in your program directory. This should produce a file called `linked.elf`
- Upload your program using `sudo python uploadProgram.py elf -i <Path to your linked.elf file here>`. If it can't open the serial port, you'll probably have to edit `communicate.py` to point to the serial device of your USB to RS232 cable. On my system, this can be found in the `/dev/serial/by-id/` directory.

## How to work with specific memory locations in C

In order to read/write the special registers, you need to be able to read and write to specific memory locations. This is unlike normal computer programming, where the operating system gives you memory locations to use when you allocate memory. This is how this is accomplished in C:

```
// Initialize a pointer that points to memory location 279.
int *gpio_modes = (int*) 279;
// Set the first GPIO to be an input and the rest to be outputs.
*gpio_modes = 0b11111110;
```

Here's an example of how VRAM can be written to:

```
// Create a pointer that points to the start of VRAM.
char *vram = (char*) 65536;

int *matrix_settings = (int*) 275;

// Fill the buffer with blue pixels.
for (int i = 0; i < 4096; i++) {
	*(vram + i) = 0b00000011;
}

// Write a "1" to make the changes take effect.
*matrix_settings = 1;
```

