This section gives background info that may be helpful in understanding the content of this wiki.

---


# What is an FPGA?

An FPGA is, effectively, a programmable device that allows you to create your own integrated circuits. An FPGA's internal connections can be changed by uploading a new design to the chip. This allows the FPGA to behave differently with different designs. This is very different from a computer's processor, as the connections in a regular processor are mostly static. To change the behavior of a processor, you give the processor a program, which is a set of instructions. An FPGA's behavior can be fundamentally changed at the circuit level. You design the circuit using a **HDL**, or **hardware description language**. For this project, I used an HDL called **SystemVerilog** to design a circuit that acts like an **R2000**, a very old computer processor chip. I had to design my processor to accept the same set of commands that the R2000 accepted. This set of instructions is called **MIPS I**.