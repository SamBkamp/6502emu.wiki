vChips are a concept in this project that refer to the implementation of other chips you can connect to the 6502 like you would in real life. The intention of this implementation is to write simplified emulation of ROM/RAM/IO/Whatever chips because on its own the 6502 doesn't really do all that much. You can of course write full-fledged detailed emulators for the RAM/ROM chips but because the codebase isn't necessarily set up for that it might get a little hacky. Feel free to submit an issue if there a specific thing you'd like to see exposed to the vChips.

vChips are stored in the modules folder in the root directory. If you add a new vChip you will have to recompile the whole program to see them implemented.

**Anatomy of a vChip:**
a vChip has 3 functions that can be exposed to the main program: init, read and write. They each do what they say on the tin. The init function is called once in the setup phase of the emulator and the read and write are called whenever there is a bus read or write. The reads are called passing an address and expect a uint8_t return value, the write passes an address and the data. The prototypes for the chip struct can be found in `prot.h` 

**Important:** The addresses are masked to the top of their address space, that means if your chip is "mounted" on address 0x8000 on the address bus, any read/write to that address will be sent to your chip starting at the offset of 0x8000. (0x8000 becomes 0x0, 0x8001 becomes 0x1 and so on)

Currently the address decode logic in bus_read/write are a mess but in the (near) future they will be decoded based on memory pages. Hang tight.

Once you've written your vChip, you need to create a header file (with the same name as the c file, for stylistic reasons) and include that in main6502.c. You then need to register your chip in the chips array with its respective functions:

```c
chips[n] = (chip){
.name = "chip_name", //this is not important to the codebase, just for readability i guess
.chip_read = your_chip_read_func,
.chip_write = your_chip_write_func,
.chip_init = your_chip_init_func
};

```
then run the init function and deal with any return value (if you need to).