# ACH-JTAG

The Advanced Communication H-Type [JTAG][jtag] (ACH-JTAG) hardware is an [USB][usb] to [JTAG][jtag] adapter with additional support for a [UART][uart] interface. Typically, it is used for target programming and debugging by [OpenOCD][openocd], and console access by any terminal emulator.

The ACH-JTAG hardware is an extended version of the Luminary ICDI interface from the [LM3S811][lm3s811] and [LM3S9B92][lm3s9b92] Evaluation Kit by [Texas Instruments][ti] with some adaptions that were inspired by the [Flyswatter][flyswatter] and the [FLOSS-JTAG v1.0][flossjtag] layout.

# Resources

## Hardware

**Note:** t.b.d.

## Software

**Note:** t.b.d.

### OpenOCD
*OpenOCD and the ACH-JTAG hardware*

#### Adaption
*OpenOCD adaption for ACH-JTAG*

# Architecture Overview

**Note:** t.b.d.

# Signal Processing Diagrams

## JTAG and SWD
*JTAG and SWD Layout at Port A*

**TODO:** Write more about the DEBUG control logic and switched driver gates.

### Schematic
*FT2232H Port A Schematic*

### Pin Assignment
*FT2232H Port A Pin Assignment*

## UART
*UART Layout at Port B*

**TODO:** Write more about the NULL-MODEM control logic and switched driver gates.

### Schematic
*FT2232H Port B Schematic*

### Pin Assignment
*FT2232H Port B Pin Assignment*

# EEPROM Setup
*FT2232H EEPROM Setup*

## Windows 7
*Step by Step on Windows 7*

### Install

#### FT_PROG

**Note:** t.b.d.

#### XML Template
*ACH-JTAG Template*

### Run FT_PROG
*Setup ACH-JTAG EEPROM*

## Linux
*Step by Step on Linux*

**Note:** t.b.d.

[flossjtag]: https://github.com/esden/floss-jtag "Free Libre Open-Source/-Hardware JTAG/UART Adapter based on FT2232H chip."
[flyswatter]: http://www.tincantools.com/assets/FLYSWATTER_REV-B.pdf "FLYSWATTER - USB JTAG & RS232"
[jtag]: http://en.wikipedia.org/wiki/JTAG "Joint Test Action Group (JTAG)"
[lm3s811]: http://www.ti.com/lit/ug/spmu030b/spmu030b.pdf "Stellaris® LM3S811 Evaluation Board : User’s Manual"
[lm3s9b92]: http://www.ti.com/lit/ug/spmu035c/spmu035c.pdf "Stellaris® LM3S9B92 Evaluation Kit : User’s Manual"
[openocd]: http://openocd.sourceforge.net/ "Open On-Chip Debugger (OpenOCD)"
[ti]: http://www.ti.com/ "Texas Instruments Incorporated."
[uart]: http://en.wikipedia.org/wiki/UART "Universal Asynchronous Receiver/Transmitter (UART)"
[usb]: http://en.wikipedia.org/wiki/USB "Universal Serial Bus (USB)"
