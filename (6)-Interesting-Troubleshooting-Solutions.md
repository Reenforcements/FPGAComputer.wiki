This section describes interesting problems I ran into along the way and how I solved them.

---

# LED Matrix - The Missing Pin

The LED matrix is fairly straightforward to drive. All you need to do is shift pixel data into 6, 64-bit shift registers. The matrix is split into two halves: the upper half and the lower half. Three shift registers are for the RGB data of the columns of the top half of the display, and the other three are for the bottom columns. There's also a 5 to 32 decoder. This lets you select which row gets lit up in the upper and lower halves. I decided to try driving the LED matrix with an Arduino first because that would be much easier to debug. 

I was almost finished hooking everything up, and then I realized, there was one decoder line missing! I counted the decoder lines on the back of the matrix, and there were only four! That would give me a 4 to 16 decoder, not the 5 to 32 decoder that I needed to drive the whole display. 

How do they expect people to drive this matrix? At first I thought, "maybe each shift register is twice as wide and the columns wrap around to the second line." I changed my Arduino program to try it. Nope, that wasn't it. I decided to search pictures of similar matricies online. Here's what I found:

![A picture of a 64x64 RGB LED matrix from DFRobot](https://github.com/Reenforcements/FPGAComputer/blob/master/Media/DFR0499_Pinout.png?raw=true)

###### Picture taken from DFRobot: [https://www.dfrobot.com/wiki/index.php/64x64_RGB_LED_Matrix_-_3mm_pitch_SKU:DFR0499](https://www.dfrobot.com/wiki/index.php/64x64_RGB_LED_Matrix_-_3mm_pitch_SKU:DFR0499)

In the picture, you can clearly see there are 5 decoder lines, not 4. The only difference between mine and these is that I have a "GND" pin where they have a "D" pin. Could it be that my matrix was just mislabelled? I checked one more source to be absolutely sure. If I drove 5v into a pin that really was a GND pin, that would __definitely__ break something. I found one more photo online to confirm my suspicions, and then I went ahead and tested it out. Yes! That was my fifth decoder line. The matrix panel worked! Here's a picture of the pinout of my LED matrix:

![The RGB LED matrix that I have.](https://github.com/Reenforcements/FPGAComputer/blob/master/Media/LEDMatrixConnectorWrong.jpg?raw=true)

# RS232 (UART) Reliability

In order to communicate with the processor and do things like upload programs and download data, I chose to use serial. The simplest serial on the DE2-115 board was the RS232 port. With a USB to RS232 cable, I could easily send and receive data from my laptop. RS232 is essentially just UART, which stands for **U**niversal **A**synchronous **R**eceiver **T**ransmitter. A UART allows you to send and receive data one bit at a time between two different systems.

Most of my problems stemmed from the "A" in the acronym: asynchronous. UART doesn't work off any sort of clock. It instead depends on both sides knowing exactly how fast data will be sent and received.

When I first got my RS232 module somewhat working, I ran into problems where some of the data was sending fine, but some was getting corrupted. I ended up using a software feature called **SignalTap** in Quartus. SignalTap is sort of like an oscilloscope, but it lets you attach probes to wires and registers in your design. I used it to peek at the RXD, TXD, and state machine in my design while it ran on the FPGA. I ended up with three potential issues that, after fixing them, the RS232 serial worked excellently.

The first issue I want to mention is clocks. My computer has a clock that it runs off of, and the FPGA has a clock that it runs off of. If my computer scales its clock down to 50Mhz just like the FPGA, they'll both run at the same rate, right? **WRONG**! Two clocks, even if they specify the same rate, _never run at the exact same rate_. One will always be slightly faster or slower than the other. If you're using two clocks for precise timing in communication, they'll eventually drift out of sync. I think this may have been one of the issues I was having with my communication. Because the protocol is asynchronous, each side needs to keep track of how much time has passed with a counter. This is how a UART knows when each bit should be on the data line for it to receive. When the clocks eventually drift out of sync, the receiver might think its getting a start bit, but in reality it could be bit 2 in the data! My solution was to reset the counter every time a start bit was received. Because the coutner was reset at the start of every byte received, the drift was no longer allowed to accumulate and get worse over the course of several bytes.

Another potential issue I realized was that I was assuming the length of the stop bit was the same size as all the other bits. If the stop bit was longer than I expected, this might've been contributing to the receiver getting out of sync with the transmitter.

The final issue has to do with using inputs from outside the FPGA. When you use inputs from outside the FPGA, you should put them into registers so their values are synchronized with the clock of the FPGA. Before synchronizing my inputs, I was seeing raw inputs in SignalTap being inconsistent with the behavior of my state machine. The other thing you should do is put the value of the synchronization register through a couple more registers in succession before you use the final value. This helps prevent something called metastability which can cause weird behavior and give unpredictable results.

# ModelSim Font Size

I'm running Quartus and its related tools on Ubuntu. I don't think Quartus is intended to run on this flavor of Linux, so I ran into some issues. One of them was the editor in ModelSim had nano sized text. Each letter was quite literally _2 pixels in height_. It was impossible to read. The right side of the screenshot is what it looked like before: 

![ModelSim with a very tiny font.](https://github.com/Reenforcements/FPGAComputer/blob/master/Media/ModelSimBad.png?raw=true)

The solution, which I found [here](https://stackoverflow.com/questions/31555431/the-font-of-my-modelsim-is-too-small-to-see) online was to change the font size to the very odd value of `-12`. To do this, perform the following steps while ModelSim isn't running:

- Open ~/.modelsim
- Find "textFontV2"
- Change "12" to "-12"
- Restart ModelSim

After these changes, the editor should look normal like this:

![ModelSim with a proper font size.](https://github.com/Reenforcements/FPGAComputer/blob/master/Media/ModelSimGood.png?raw=true)

# Megafunction Wizard Freezing

When using the Megafunction Wizard on Ubuntu, the wizard will freeze as soon as you try to edit any parameters onscreen. The problem has to do with scroll bars on the Megafunction Wizard window. If you stretch the window so the scroll bars disappear before clicking anything in the window, the wizard will not freeze. I found this solution [here.](https://alteraforum.com/forum/showthread.php?t=47561)

# The 19GB Compilation

When I first tried to synthesize my processor, Quartus was running out of memory. I had to try my compilation on a whole different computer, one with much more ram. After I moved my Ubuntu virtual machine to the new computer, I tried compiling it again. Not only did it take a long time, but Quartus used a whopping **19 GB of RAM!** What was going on here?

To make a RAM, I just declared a big array in SystemVerilog and used it as I saw fit. It turns out that, depending on how you access that array, Quartus will synthesize a completely different circuit. When Quartus sees a big array like that, it tries to synthesize an `ALTSYNCRAM` component in its place. This component will use the M9K memory blocks on the FPGA, which are very efficient in both resource usage and compile time. Because of the way I was accessing my RAM though, Quartus couldn't use these RAM blocks and instead had to make the ram out of logic elements. This was extremely inefficient in terms of both synthesis time, system memory, and the resulting circuit.

To solve this, I explicitly generated my own `ALTSYNCRAM` component using the Megafunction Wizard and integrated it into my Memory module. I ran my Memory_TB in ModelSim to ensure that the functionality of my module wasn't compromised when I switched over to the `ALTSYNCRAM` component. After I verified it functioned the same, I tried compiling my design. Synthesis was not only very fast, but Quartus used so little RAM in compiling that I could switch back to my original development computer.

# MIPS R2000 Diagrams

I tried to make my processor functionally the same as the old R2000 processor. Because of that, I had to follow diagrams that showed how the R2000 worked. There were a couple problems with that, though. Most of the diagrams I found online I actually found to be incorrect or oversimplified.

First, the processor has extra connections that allow pipeline steps to be skipped. One such connection allows the ALU result to be immediately used in the next cycle even before it has a chance to be written back to the register file.

The second thing I found to be incorrect was the number of pipeline steps. I believe the R2000 is supposed to have 5 pipelining steps, but I ended up having 3 to make the processor compatible with the code generated by the MIPS compiler I was using.

# Libraries - What does "_ver" ean?

When generating a Megafunction, the wizard will often tell you that if you want to use your generated module in a simulation, you need to include a specific library. I was trying to simulate my memory one day, but ModelSim kept saying it couldn't find certain components. I was confused why it was saying that, because I thought I was including the correct libraries. It turns out there's a huge difference between the libraries with and without "\_ver" in their name. That "\_ver" stands for **Ver**ilog. If you're working with Verilog or SystemVerilog, you need to include the libraries ending in "\_ver". The other libraries without "\_ver" are VHDL libraries and are **not** compatible with Verilog.