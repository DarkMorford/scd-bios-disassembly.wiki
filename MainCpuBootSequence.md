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

After this basic hardware initialization, the BIOS checks to see if it is performing a warm or cold boot.

## Warm Boot ##
If the console is performing a warm boot (i.e., the RESET button was pressed), the BIOS resets the stack pointer to the initial value given in the system vector table. It then waits for the VDP to complete any running DMA operations, then performs a region check to ensure the Genesis and Sega CD regions match. If the region is correct, the BIOS checks for a bootable cartridge mapped at $400000. If a cartridge is not found, the BIOS silences the PSG, resets the VDP (by clearing VRAM/CRAM/VSRAM and setting the registers to defaults), and jumps to the "End Boot" phase. If a bootable cartridge is found, the BIOS initializes the remaining hardware (see below) and jumps to the cart's startup code.

## Cold Boot ##
For a cold boot, the BIOS first resets the VDP registers and memory, then performs a region check. If the region matches, it clears the sub-CPU's entire PRG-RAM (all four banks) and the 2M Word RAM. The system then enters the "End Boot" phase.

## End Boot ##
In this phase, the BIOS first attempts to boot a cartridge (at $400000) as described above. If a bootable cartridge is not found, it performs the remaining hardware initialization tasks:

* Install error/interrupt vectors into the in-memory vector table
* Configure the controller ports for standard 3- or 6-button control pads
* Load a full audio driver into the Z80
* Load the three parts of the sub-CPU program code into its PRG-RAM
* Reset the VDP registers to defaults
* Reset the color at (Palette 0, Color 0) to black ($000)

The main CPU then clears its inter-CPU communication registers and waits for the sub-CPU to do the same. It calls `sub_1800(1, 4)` - which I don't yet know the purpose of - and finally enters the main state-machine loop, beginning with attract mode.