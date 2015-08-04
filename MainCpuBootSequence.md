# Main CPU Boot Sequence #

Assuming a game cartridge is not inserted (in which case the BIOS is mapped to $400000 and the cartridge boots normally), the Main CPU BIOS is mapped to $0000 and is the first code that is run when the Sega CD is powered on.

## Initialization ##
The initialization phase begins at address $426, which is the RESET vector specified in the system vector table. This is a "standard" Sega Genesis initialization sequence, with the addition of a redundant palette clearing. This performs the following steps:

* TMSS security check
* Clear all CRAM data (This is the added redundant step)
* Load VDP registers with sane defaults
    * This also triggers a DMA fill which clears VRAM
* Install a dummy program into the Z80
* Clear the main CPU's work RAM
* Clear CRAM
* Clear VSRAM
* Silence the four PSG channels
* Disable interrupts