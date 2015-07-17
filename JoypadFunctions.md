# Joypad (I/O) #

The Sega Genesis/Sega CD has three I/O ports. Two of these are used for the game controllers, and the third is an "extension" port found only on the Model 1 Genesis console. While both 3- and 6-button controllers are available, it appears that this BIOS only supports the 3-button variety.

## Data Format ##

The BIOS stores controller state in a bit-packed, active-high format. This is convenient because a standard 3-button controller can produce 8 digital inputs (Up, Down, Left, Right, Start, A, B, and C); therefore, the state of the controller at a given moment can be stored in a single byte. Inputs are stored as active-high: if a button is being pressed, its corresponding bit is a 1. The data byte is laid out as follows:

            7       6       5       4       3       2       1       0
        -----------------------------------------------------------------
    MSB | Start | A     | C     | B     | Right | Left  | Down  | Up    | LSB
        -----------------------------------------------------------------

## Variables ##

**joy1down** ($FFFE20): Stores the current state of controller 1 in packed active-high format  
**joy2down** ($FFFE22): As above, but for controller 2

## Functions ##

### readJoypads ($10C6) ###
Reads the current state of both controllers.

### setupJoypads ($111E) ###
Configures all three I/O ports for normal use.
* TH-INT Prohibited
* PD6 output mode
* PD0–PD5 input mode