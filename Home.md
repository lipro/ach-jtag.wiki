# ACH-JTAG

The Advanced Communication H-Type [JTAG][jtag] (ACH-JTAG) hardware is an [USB][usb] to [JTAG][jtag] adapter with additional support for a [UART][uart] interface. Typically, it is used for target programming and debugging by [OpenOCD][openocd], and [console][system_console] access by any terminal emulator.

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

An [FT2232H][ft2232h] [USB][usb] controller is included to provide [JTAG][jtag] and serial console ports. This is a multi-purpose [USB][usb] serial controller which may be programmed for particular application. The ACH-JTAG hardware assigns a debug function ([JTAG][jtag] or [SWD][swd]) to port A and serial communication ([RS-232][rs232]) to port B.

[![Architecture Overview][ach_jtag_architecture_verview_png_thumb]][ach_jtag_architecture_verview_png]

| *AxBUS:* | DBGEN# | DBGMOD | Operation | *BxBUS:* | SWOEN | Operation |
|:--- |:---:|:---:|:---:|:--- |:---:|:---:|
|| 0 | 0 | [SWD][swd] || 0 | [RS-232][rs232] |
|| 0 | 1 | [JTAG][jtag] || 1 | SWO |
|| 1 | X | none ||||

# Signal Processing Diagrams

## JTAG and SWD
*JTAG and SWD Layout at Port A*

**TODO:** Write more about the DEBUG control logic and switched driver gates.

### Schematic
*[FT2232H][ft2232h] Port A Schematic*

### Pin Assignment
*[FT2232H][ft2232h] Port A Pin Assignment*

## UART
*UART Layout at Port B*

**TODO:** Write more about the NULL-MODEM control logic and switched driver gates.

### Schematic
*[FT2232H][ft2232h] Port B Schematic*

### Pin Assignment
*[FT2232H][ft2232h] Port B Pin Assignment*

# EEPROM Setup
*[FT2232H][ft2232h] EEPROM Setup*

[OpenOCD][openocd] will expact some basic USB setup informations in the [USB Standard Device Descriptor table][usb_devdes] to use the [JTAG][jtag] layout as defined in the table above ([FT2232H Port A Pin Assignment](#jtag-and-swd)) -- that are:

| Offset | Field | Size | Value | Content | Description | Notes |
|:--- |:--- |:--- |:--- |:--- |:--- |:--- |
| 8 | `idVendor` | 2 | ID | **0x0403** | Vendor ID | [Assigned by USB Org](http://usb-ids.gowdy.us/read/UD/0403) |
| 10 | `idProduct` | 2 | ID | **0x6010** | Product ID | [Assigned by Manufacturer](http://usb-ids.gowdy.us/read/UD/0403/6010) |
||||||| [FTDI VID and PID Guidelines](http://www.ftdichip.com/Support/Documents/TechnicalNotes/TN_100_USB_VID-PID_Guidelines.pdf) |
| 14 | `iManufacturer` | 1 | Index | *point to M/S* | Index of Manufacturer | [String Descriptor](http://www.beyondlogic.org/usbnutshell/usb5.shtml#StringDescriptors) |
||||| M/S: | **Alere Technologies GmbH** ||
| 15 | `iProduct` | 1 | Index | *point to P/S* | Index of Product | [String Descriptor](http://www.beyondlogic.org/usbnutshell/usb5.shtml#StringDescriptors) |
||||| P/S: | **ACH-JTAG** ||
| 16 | `iSerialNumber` | 1 | Index | *point to S/N* | Index of Serial Number | [String Descriptor](http://www.beyondlogic.org/usbnutshell/usb5.shtml#StringDescriptors) |
||||| S/N: | **AJ000000** | random generated,<br />beginning with **AJ** |

The [FT2232H][ft2232h] controller is connected to an on-board [EEPROM][eeprom]. This [EEPROM][eeprom] will be used to hold controllers default operation setup and customize the USB description strings and identifier for [OpenOCD][openocd]. First before using the ACH-JTAG __you have to setup__ the [EEPROM][eeprom] content with initial data as describe below. In normal case this will be done already by the board manufacturing process.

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

[ach_jtag_architecture_verview_png_thumb]: wiki/images/thumbs/overview_%28dp_chart%29.png "ACH-JTAG : Architecture Overview"
[ach_jtag_architecture_verview_png]: images/overview_%28dp_chart%29.png "ACH-JTAG : Architecture Overview"
[eeprom]: http://en.wikipedia.org/wiki/EEPROM "Electrically Erasable Programmable Read-Only Memory (EEPROM)"
[flossjtag]: https://github.com/esden/floss-jtag "Free Libre Open-Source/-Hardware JTAG/UART Adapter based on FT2232H chip."
[flyswatter]: http://www.tincantools.com/assets/FLYSWATTER_REV-B.pdf "FLYSWATTER - USB JTAG & RS232"
[ft2232h]: http://www.ftdichip.com/Products/ICs/FT2232H.html "FT2232H - Hi-Speed Dual USB UART/FIFO IC"
[jtag]: http://en.wikipedia.org/wiki/JTAG "Joint Test Action Group (JTAG)"
[lm3s811]: http://www.ti.com/lit/ug/spmu030b/spmu030b.pdf "Stellaris® LM3S811 Evaluation Board : User’s Manual"
[lm3s9b92]: http://www.ti.com/lit/ug/spmu035c/spmu035c.pdf "Stellaris® LM3S9B92 Evaluation Kit : User’s Manual"
[openocd]: http://openocd.sourceforge.net/ "Open On-Chip Debugger (OpenOCD)"
[rs232]: http://en.wikipedia.org/wiki/RS-232 "Standard for serial communication transmission of data (RS-232)"
[swd]: http://en.wikipedia.org/wiki/Joint_Test_Action_Group#Serial_Wire_Debug "Serial Wire Debug (SWD)"
[system_console]: http://en.wikipedia.org/wiki/System_console "System console"
[ti]: http://www.ti.com/ "Texas Instruments Incorporated."
[uart]: http://en.wikipedia.org/wiki/UART "Universal Asynchronous Receiver/Transmitter (UART)"
[usb]: http://en.wikipedia.org/wiki/USB "Universal Serial Bus (USB)"
[usb_devdes]: http://www.beyondlogic.org/usbnutshell/usb5.shtml#DeviceDescriptors "USB Standard Device Descriptor table"
