vChips are a concept in this project that refer to the implementation of other chips you can connect to the 6502 like you would in real life. The intention of this implementation is to write simplified emulation of ROM/RAM/IO/Whatever chips because on its own the 6502 doesn't really do all that much. You can of course write full-fledged detailed emulators for the RAM/ROM chips but because the codebase isn't necessarily set up for that it might get a little hacky. Feel free to submit an issue if there a specific thing you'd like to see exposed to the vChips.

vChips are stored in the modules folder in the root directory. If you add a new vChip you will have to recompile the whole program to see them implemented.

### Anatomy of a vChip:
a vChip has 3 functions that can be exposed to the main program: init, read and write. They each do what they say on the tin. The init function is called once in the setup phase of the emulator and the read and write are called whenever there is a bus read or write. The reads are called passing an address and expect a uint8_t return value, the write passes an address and the data. The prototypes for the chip struct can be found in `prot.h` 

**Important:** The addresses are **NOT** masked, that means the vChips will get the raw address sent to them. This is not ideal but it was between this and O(n) address decoding logic. If you have a better solution submit an issue or a PR with your ideas.

The address decode logic works on memory pages. When a read or write function is called, the address is rounded down to the nearest page boundary (256 bytes). This page-aligned address is then used as the index to a look up table (0-255 = page 1 = index 0, 256-511 = page 2 = index 1 etc). The look up table contains a reference to the vChip instance and its respective function hooks. 

Once you've written your vChip, you need to create a header file (with the same name as the c file, for stylistic reasons) and include that in main6502.c. You then need to register your chip in the chips array with its respective functions. You register your chip by instantiating a chip struct with your vChip and then adding references to your vChip in the chips array.

example:

```c
chip chip_name = (chip){
    .name = "chip_name", //this is not important to the codebase, just for readability i guess
    .chip_read = your_chip_read_func,
    .chip_write = your_chip_write_func,
    .chip_init = your_chip_init_func
};

for(int i = starting_page; i <= ending_page; i+=256){
    chips[i>>8] = &chip_name;
}
uint8_t *ret_val = (*chip_name.chip_init)(); //optional, not required 
```