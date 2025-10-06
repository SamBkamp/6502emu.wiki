## The purpose of this page is to give a cursory overview of the different components in the codebase and how they work together.

Everything originates in the `main6502.c` folder. This the core that brings all the different sections together. The main function initializes the global data like the cpu context and cpu registers. It also reads any command-line arguments, loads external files and initializes the vChips. 

Alongside initialization, the main file also contains some core functionality, such as the `step()` function, `reset()` function and the bus reads and writes. 

#### Step function

The step function, as the name suggests, does the 'stepping' of the 6502. There are a lot of logging stuff going on here but the core of the step function involves reading the PC register of the CPU then calling the associated addressing mode and opcode. 

The step function "knows" what opcode and addressing mode to call to execute the instruction using a lookup table defined in `opcode_table.h`. The table is an array of `opcode` structs which are defined in `prot.h`. Each entry in this table contains a char* for the instruction name (such as "lda", "jsr" etc), a opcode function pointer and an addressing mode function pointer. All of these functions are declared in `opcodes.h` and defined in `opcodes.c`. 

#### Reset function

The reset function sets up the 6502's initial state. It does this by reading from the reset vector addresses and setting the cpus program counter to whatever is there. In my opinion this function is too out-of-emulator for me and I would like to see this refactored to be more faithful of how the actual 6502 does it. That's neither here nor there though.

#### bus read and bus writes

These function seek to emulate the data and address busses of the 6502, however they also pull double duty of address decoding. This is a necessity as we don't emulate the actual physical connections between chips so we need some code that will direct bus reads and bus writes to the vChips. 

When a read or write is sent to a vChip, the address is masked to align with the start of the vChip address space. IE. if the ROM chip is bound to address 0x8000 to 0xFFFF of the 6502, the read and write functions will turn 0x8000 to 0x0 for the vChip as any read from 0x8000 from the 6502 is reading from the beginning of the ROM chip. You can read more about this in the vChips section.  
