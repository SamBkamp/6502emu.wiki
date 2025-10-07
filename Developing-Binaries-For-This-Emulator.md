This is a short guide explaining how to develop for this emulator.

This emulator functions as closely as possible to the real thing but there are a few quirks.

As there is no "off" button or an emulated chip enable/vss pin we need to work around that in order to "turn off" ie end the emulator. This is done using the custom opcode 0xbb (bb as in bye bye :smiley_cat:). This opcode will work everywhere. 

By default, your binary will be loaded into the ROM (which by default starts at 0x8000 and ends at 0xFFFF). This of course can be changed with a custom (vChip)[https://github.com/SamBkamp/6502emu/wiki/vChips]. Because of this your binary also has access to all the 6502 vectors (like reset and brk). You have to overwrite at least the reset vector in order for your code to to execute. 

This emulator expects a 2 byte BRK instruction, and the PC will be set to 2 after the BRK instruction when a BRK is called. vasm doesn't support this natively, which is annoying. 

There are example binaries in the example_bins folder and its source code in example_bins/src. 

If you have any questions or inquiries or bug requests please feel free to submit an issue here.