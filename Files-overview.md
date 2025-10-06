The purpose of this page is to explain each file does and what you can expect from there. This project is heavily siloed intentionally in the hopes it will help with maintainability.

### main6502.c
This file combines all other files and runs the actual emulator. It contains the step, reset and bus read/write functions.

### prot.c/.h
These files are nominally for function prototypes and typedefs used all around the project, such as the opcodes struct, the cpu context struct and the bus read and write prototypes. However prot.c specifically has also becoming the dumping grounds for random non-emulator helper functions I did not want clogging up the main file like license printing, file loading and some formatted prints for registers and such. You may critique this as bad program design and I would agree with you.

### opcodes.c/.h
These files contain the prototypes and definitions of all the opcodes and addressing modes. They should be relatively organized by opcode type (stores, loads, branches etc) but its not perfect. It also contains a helper function `get_16_bit_from()` that is only available to opcodes.c which turns little endian addresses into 16 bit uints.

### opcode_table.h
This file contains a big ass table indexed by opcode. Each entry contains the appropriate combination of addressing mode and opcode function. The opcodes are defined to follow the spec listed by western design center and their 65C02(s). Any opcode with `null` addressing modes or opcode function is unimplemented.

### modules/*
These files contain the implementations for various vChips. Read more about them on the dedicated wiki page. 