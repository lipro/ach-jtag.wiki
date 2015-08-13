# ACH-JTAG

The Advanced Communication H-Type [JTAG][jtag] (ACH-JTAG) hardware is an
[USB][usb] to [JTAG][jtag] adapter with additional support for a [UART][uart]
interface. Typically, it is used for target programming and debugging by
[OpenOCD][openocd], and [console][system_console] access by any terminal
emulator.

The ACH-JTAG hardware is an extended version of the Luminary ICDI interface
from the [LM3S811][lm3s811] and [LM3S9B92][lm3s9b92] Evaluation Kit by
[Texas Instruments][ti] with some adaptions that were inspired by the
[Flyswatter][flyswatter] and the [FLOSS-JTAG v1.0][flossjtag] layout.

# Resources

## Hardware

The documentation and construction data are stored in the Git repository
[ach-jtag][ach_jtag] underneath the Github project [Li-Pro.Net][lipro]. This
Wiki page is the only documentation that exists so far. In the section
*[Architecture Overview](#architecture-overview)* you will find all the
principles and ideas for the upcoming design. The plan is to provide a
complete set of construction and manufacturing data. The design tool will be
either [KiCAD][kicad] and/or [Eagle][eagle].

## Software

The ACH-JTAG hardware will be supported by [OpenOCD][openocd] and maybe
anytime in the future by other open source [JTAG][jtag] utilities. The
[OpenOCD][openocd] implementation is currently an ongoing process. The
plan is a full support by the mainline [OpenOCD][openocd] source code in
near future.

### OpenOCD
*[OpenOCD][openocd] and the ACH-JTAG hardware*

[OpenOCD][openocd] can be used for basic hardware access and manipulation, for
example dump memory, erase and write on-chip Flash memory or release a hardware
reset. Beyond this, it can be used for full source level software debugging
together with the GNU Debugger (gdb). In this case [OpenOCD][openocd] plays the
role of a remote monitor daemon and converts debug sessions into raw hardware
debug sessions.

This section describes the ongoing implementation of ACH-JTAG into the mainline
[OpenOCD][openocd] source code.

#### Adaption
*[OpenOCD][openocd] adaption for ACH-JTAG*

Up to now the mainline [OpenOCD][openocd] has no support for the upcoming new
ACH-JTAG interface. All the ongoing developments for ACH-JTAG are hosted
underneath the Github project [Li-Pro.Net][lipro]:

* [OpenOCD][openocd]: <https://github.com/lipro/openocd>

There are several branches to insert ACH-JTAG support into [OpenOCD][openocd]:

| Branch | Description | URL |
|:--- |:--- |:--- |
| `devel/fixes` | common fixes | <https://github.com/lipro/openocd/tree/devel/fixes> |
| `devel/ftdi` | FTDI backend **ftdi** extensions | <https://github.com/lipro/openocd/tree/devel/ftdi> |
| `devel/ft2232` | FTDI backend **ft2232** extensions | <https://github.com/lipro/openocd/tree/devel/ft2232> |
| `devel/luminary_icdi` | ICDI interface extensions | <https://github.com/lipro/openocd/tree/devel/luminary_icdi> |
| `devel/achjtag` | ACH-JTAG interface setup | <https://github.com/lipro/openocd/tree/devel/achjtag> |
| `devel/alere` | Alere board configurations | <https://github.com/lipro/openocd/tree/devel/alere> |
||||
| **for-deb-0.7.0** | Merge for packaging v0.7.0 | <https://github.com/lipro/openocd/tree/for-deb-0.7.0> |
| **for-deb-0.6.1** | Merge for packaging v0.6.1 | <https://github.com/lipro/openocd/tree/for-deb-0.6.1> |
| **for-deb-0.6.0** | Merge for packaging v0.6.0 | <https://github.com/lipro/openocd/tree/for-deb-0.6.0> |

# Architecture Overview

An [FT2232H][ft2232h] [USB][usb] controller is included to provide [JTAG][jtag]
and serial console ports. This is a multi-purpose [USB][usb] serial controller
which may be programmed for particular application. The ACH-JTAG hardware
assigns a debug function ([JTAG][jtag] or [SWD][swd]) to port A and serial
communication ([RS-232][rs232]) to port B.

[![Architecture Overview][ach_jtag_architecture_verview_png_thumb]][ach_jtag_architecture_verview_png]

| *AxBUS:* | DBGEN# | DBGMOD | Operation | *BxBUS:* | SWOEN | Operation |
|:--- |:---:|:---:|:---:|:--- |:---:|:---:|
|| 0 | 0 | [SWD][swd] || 0 | [RS-232][rs232] |
|| 0 | 1 | [JTAG][jtag] || 1 | SWO |
|| 1 | X | none ||||

# Signal Processing Diagrams

## JTAG and SWD
*[JTAG][jtag] and [SWD][swd] Layout at Port A*

**TODO:** Write more about the DEBUG control logic and switched driver gates.

### Schematic
*[FT2232H][ft2232h] Port A Schematic*

[![FT2232H Port A Layout][ach_jtag_jtag_and_swd_layout_at_port_a_png_thumb]][ach_jtag_jtag_and_swd_layout_at_port_a_png]

### Pin Assignment
*[FT2232H][ft2232h] Port A Pin Assignment*

| Pin | Name | Function | Description | Direction | Initial State | Controlled by |
|:---:|:--- |:--- |:--- |:--- |:---:|:--- |
| 16 | *ADBUS0* | **TCK** | **TAP Clock** | Output | 0 | **HW:** MPSSE |
||| **SWDCLK** | **[SWD][swd] Clock** ||| **SW:** *[OpenOCD][openocd]<sup>1</sup>* |
| 17 | *ADBUS1* | **TDI** | **TAP Data In<sup>2</sup>** | Output | 0 | **HW:** MPSSE |
||| **SWDO** | **[SWD][swd] Data Out** ||| **SW:** *[OpenOCD][openocd]<sup>1</sup>* |
| 18 | *ADBUS2* | **TDO** | **TAP Data Out<sup>2</sup>** | Input || **HW:** MPSSE |
||| **SWDI** | **[SWD][swd] Data In** ||| **SW:** *[OpenOCD][openocd]<sup>1</sup>* |
| 19 | *ADBUS3* | **TMS** | **TAP Mode Select** | Output | 0 | **HW:** MPSSE |
||| **SWDWE** | **[SWD][swd] Write Enable** ||| **SW:** *[OpenOCD][openocd]<sup>1</sup>* |
| 21 | *ADBUS4* | **TRST** | **TAP Reset** | Output | 0 | **SW:** [OpenOCD][openocd] |
||| *-* | *not used* ||||
| 22 | *ADBUS5* | **SRST** | **System Reset** | Output | 0 | **SW:** [OpenOCD][openocd] |
| 23 | *ADBUS6* | **DBGEN#** | **Debug Mode Enable** | Output | 1 | **SW:** [OpenOCD][openocd] |
| 24 | *ADBUS7* | **DBGMOD** | **Debug Mode Select** | Output | Z | **SW:** [OpenOCD][openocd] |
| 26 | *ACBUS0* | **VSENSE** | **Voltage Detection** | Input || **SW:** *[OpenOCD][openocd]<sup>1</sup>* |
| 27 | *ACBUS1* | **TRSTSENSE** | **TRST Detection** | Input || **SW:** *[OpenOCD][openocd]<sup>1</sup>* |
| 28 | *ACBUS2* | **SRSTSENSE** | **SRST Detection** | Input || **SW:** *[OpenOCD][openocd]<sup>1</sup>* |
| 29 | *ACBUS3* | **JQ-/RXLED** | **[JTAG][jtag] Queue LED<sup>3</sup>** | Output | 1 | **SW:** [OpenOCD][openocd] |
|||| **[JTAG][jtag] RxData LED<sup>3</sup>** ||||
||| *-* | *not used* ||||
| 30 | *ACBUS4* | **JS-/TXLED** | **[JTAG][jtag] Session LED<sup>3</sup>** | Output | 1 | **SW:** [OpenOCD][openocd] |
|||| **[JTAG][jtag] TxData LED<sup>3</sup>** ||||
||| *-* | *not used* ||||
| 32 | *ACBUS5* | *GPIOH5* |||||
| 33 | *ACBUS6* | *GPIOH6* | *free for further usage* ||||
| 34 | *ACBUS7* | *GPIOH7* |||||

> <sup>1</sup> Not yet implemented!

> <sup>2</sup> On TAP side!

> <sup>3</sup> Depends on the [OpenOCD][openocd] driver backend!

## UART
*[UART][uart] Layout at Port B*

**TODO:** Write more about the NULL-MODEM control logic and switched driver gates.

### Schematic
*[FT2232H][ft2232h] Port B Schematic*

[![FT2232H Port B Layout][ach_jtag_uart_layout_at_port_b_png_thumb]][ach_jtag_uart_layout_at_port_b_png]

### Pin Assignment
*[FT2232H][ft2232h] Port B Pin Assignment*

| Pin | Name | Function | Description | Direction | Initial State | Controlled by |
|:---:|:--- |:--- |:--- |:--- |:---:|:--- |
| 38 | *BDBUS0* | **TXD** | **Console [UART][uart] TxD<sup>3</sup>** | Output | X | **HW:** [RS-232][rs232] |
| 39 | *BDBUS1* | **RXD** | **Console [UART][uart] RxD<sup>3</sup>** | Input || **HW:** [RS-232][rs232] |
||| **SWO** | **[SWD][swd] Trace Out<sup>2</sup>** ||| **SW:** *[OpenOCD][openocd]<sup>1</sup>* |
| 40 | *BDBUS2* | **RTS#** | **Console [UART][uart] RTS<sup>3</sup>** | Output | X | **HW:** [RS-232][rs232] |
| 41 | *BDBUS3* | **CTS#** | **Console [UART][uart] CTS<sup>3</sup>** | Input || **HW:** [RS-232][rs232] |
| 43 | *BDBUS4* | **DTR#** | **Console [UART][uart] DTR<sup>3</sup>** | Output | 0 | **HW:** [RS-232][rs232] |
||| **SWOEN** | **[SWD][swd] Trace Out Enable** ||| **SW:** *[OpenOCD][openocd]<sup>1</sup>* |
| 44 | *BDBUS5* | **DSR#** | **Console [UART][uart] DSR<sup>3</sup>** | Input || **HW:** [RS-232][rs232] |
| 45 | *BDBUS6* | *DCD#* |||||
| 46 | *BDBUS7* | *RI#* | *free for further usage* ||||
| 48 | *BCBUS0* | *TXDEN* |||||
| 52 | *BCBUS1* ||||||
| 53 | *BCBUS2* ||||||
| 54 | *BCBUS3* | **RXLED** | **Console [UART][uart] RxD LED** | Output | X | **HW:** [RS-232][rs232] |
| 55 | *BCBUS4* | **TXLED** | **Console [UART][uart] TxD LED** | Output | X | **HW:** [RS-232][rs232] |
| 57 | *BCBUS5* ||||||
| 58 | *BCBUS6* || *free for further usage* ||||
| 59 | *BCBUS7* | PWRSAVE |||||

> <sup>1</sup> Not yet implemented!

> <sup>2</sup> On TAP side!

> <sup>3</sup> Cross wired with corresponding [RS-232][rs232] signal on target
               console [UART][uart] side (Null-modem):

> > *corresponding [RS-232][rs232] signals are:*

> > TxD &rarr; RxD and RxD &larr; TxD

> > RTS# &rarr; CTS# and CTS# &larr; RTS#

> > DTR# &rarr; DSR# and DSR# &larr; DTR#

# EEPROM Setup
*[FT2232H][ft2232h] [EEPROM][eeprom] Setup*

[OpenOCD][openocd] will expact some basic USB setup informations in the
[USB Standard Device Descriptor table][usb_devdes] to use the [JTAG][jtag]
layout as defined in the table above
([FT2232H Port A Pin Assignment](#jtag-and-swd)) -- that are:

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

The [FT2232H][ft2232h] controller is connected to an on-board [EEPROM][eeprom].
This [EEPROM][eeprom] will be used to hold controllers default operation
setup and customize the USB description strings and identifier for
[OpenOCD][openocd]. First before using the ACH-JTAG __you have to setup__ the
[EEPROM][eeprom] content with initial data as describe below. In normal case
this will be done already by the board manufacturing process.

## Windows 7
*Step by Step on Windows 7*

### Install

#### FT_PROG

1. Follow the instructions on the [FTDI][ftdi] website for installing the
   latest version of the *[D2XX drivers][d2xx_drv]* (required to run the
   application).
    * <http://www.ftdichip.com/Support/Documents/InstallGuides.htm>
2. Download the latest version of [FT_PROG][ft_prog] from the Utility section
   of the [FTDI Support][ftdi_support] website. At the time of writing this
   description *v2.8.2.0* was the latest version.
    * ZIP: <http://www.ftdichip.com/Support/Utilities/FT_Prog_v2.8.2.0.zip>
    * AN: <http://www.ftdichip.com/Support/Documents/AppNotes/AN_124_User_Guide_For_FT_PROG.pdf>
3. Unzip all files from the .zip folder that you have downloaded to the
   required location of your choice.
4. Start the extracted Windows installation programm and follow the wizard.
5. **Note:** [FT_PROG][ft_prog] requires the *Microsoft .NET Framework 4.0*
   installed on your system to run. This can be obtained from the Microsoft
   website:
    * <http://www.microsoft.com/download/en/details.aspx?id=17851&WT.mc_id=MSCOM_EN_US_DLC_DETAILS_121LSUS007996>
6. Download and follow the wizard for installing *.NET 4.0* if you do not have
   this already installed on your system.
7. To run the application double click on the `FT_PROG.exe` icon (default
   installation path is `C:\Program Files (x86)\FTDI\FT_Prog`).

#### XML Template
*ACH-JTAG Template*

1. Download latest [FT_PROG][ft_prog] template for the ACH-JTAG from this
   website:
    * <https://github.com/lipro/ach-jtag/raw/master/ft_prog/achjtag.xml>
2. Copy the [XML][xml] file to the required location of your choice. I prefere
   the [FT_PROG][ft_prog] default template path (default is
   `C:\Program Files (x86)\FTDI\FT_Prog\Templates`).

### Run FT_PROG
*Setup ACH-JTAG [EEPROM][eeprom]*

1. Connect the ACH-JTAG to your Windows 7 PC.
2. Click in the `FT_PROG.exe` icon to run the application.
3. Press the `F5` button on your keyboard and check you can see your
   [FT2232H][ft2232h] device in the device tree.
   [![FT_Prog device tree ACH-JTAG][ft_prog_device_tree_achjtag_png_thumb]][ft_prog_device_tree_achjtag_png]
4. Select the [FT2232H][ft2232h] device and apply template from file:
   [![FT_Prog apply template ACH-JTAG][ft_prog_apply_template_achjtag_png_thumb]][ft_prog_apply_template_achjtag_png]
5. Go to the template path where you have save the [XML][xml] file
   `achjtag.xml` and open this [FT_PROG][ft_prog] template file. Click `OK`
   when the template was successfully applied.
   [![FT_Prog template applied ACH-JTAG][ft_prog_template_applied_achjtag_png_thumb]][ft_prog_template_applied_achjtag_png]
6. Select the [FT2232H][ft2232h] device and program the device [EEPROM][eeprom]:
   [![FT_Prog program device ACH-JTAG][ft_prog_program_device_achjtag_png_thumb]][ft_prog_program_device_achjtag_png]
7. Disconnect the ACH-JTAG from your Windows 7 PC.

## Linux
*Step by Step on Linux*

All steps were tested under Ubuntu 14.04 LTS.

### Install

Prepare your Linux desktop because you will need to build the
[libFTDI][libftdi] tools from source.

1. Update Ubuntu repositories

   ```console
   sudo apt-get update
   ```
2. Install the build tools

   ```console
   sudo apt-get install build-essential
   sudo apt-get install git-core
   sudo apt-get install cmake
   sudo apt-get install doxygen           # for building documentations
   ```
3. Install dependencies

   ```console
   sudo apt-get install libusb-1.0-0-dev  # if the system comes with older version
                                          # like 1.0.8 or earlier, it is recommended
                                          # you build libusbx-1.0.14 or later
   sudo apt-get install libconfuse-dev    # for ftdi-eeprom
   sudo apt-get install swig python-dev   # for python bindings
   sudo apt-get install libboost-all-dev  # for C++ binding and unit test
   ```

#### libFTDI

1. Clone the git repository and change to latest development branch

   ```console
   git clone https://github.com/lipro/libftdi.git
   cd libftdi
   git checkout devel/ftdi_eeprom
   ```
2. Build the git source and install temporary

   ```console
   mkdir build
   cd build
   cmake  -DCMAKE_INSTALL_PREFIX="/var/tmp/libftdi12" ../
   make
   make install
   ```
3. Fix udev rules for generic user access permissions

   ```console
   sudo cp ../packages/99-libftdi.rules /etc/udev/rules.d/99-libftdi.rules
   sudo reload udev
   ```

#### Configuration for ftdi_eeprom
*ACH-JTAG Configuration*

1. Download latest [libFTDI][libftdi] configuration for the ACH-JTAG from this
   website:
    * <https://github.com/lipro/ach-jtag/raw/master/ftdi_eeprom/achjtag.cfg>
2. Copy the configuration file to a location of your choice. I prefere the
   temporary location of [libFTDI][libftdi] `/var/tmp/libftdi12`).

For example:
```console
wget -O /var/tmp/libftdi12/achjtag.cfg \
     https://github.com/lipro/ach-jtag/raw/master/ftdi_eeprom/achjtag.cfg
```

### Run ftdi_eeprom
*Setup ACH-JTAG [EEPROM][eeprom]*

On any console put in:

```console
LD_LIBRARY_PATH=/var/tmp/libftdi12/lib \
    /var/tmp/libftdi12/bin/ftdi_eeprom --flash-eeprom \
    /var/tmp/libftdi12/achjtag.cfg
```
```
FTDI eeprom generator v0.17
(c) Intra2net AG and the libftdi developers <opensource@intra2net.com>
FTDI read eeprom: 0
EEPROM size: 128
Used eeprom space: 120 bytes
FTDI write eeprom: 0
FTDI close: 0
```

#### Check EEPROM content

Run all this commands in the build directory from above (`libftdi/build`).
All this commands will never installed by `make install`.

```console
./examples/find_all_pp -v 0x0403 -p 0x6010
```
```
Found devices ( VID: 0x403, PID: 0x6010 )
------------------------------------------------
FTDI (0x165a540): Alere Technologies GmbH, ACH-JTAG, AJ000000 (Open OK)
```

```console
./examples/eeprom -v 0x0403 -p 0x6010 -P ACH-JTAG
```
```
Chip type 4 ftdi_eeprom_size: 128
0x000: 01 08 03 04 10 60 00 07  80 32 08 00 00 00 9a 30 .....`.. .2.....0
0x010: ca 12 dc 12 00 00 00 00  46 00 30 03 41 00 6c 00 ........ F.0.A.l.
0x020: 65 00 72 00 65 00 20 00  54 00 65 00 63 00 68 00 e.r.e. . T.e.c.h.
0x030: 6e 00 6f 00 6c 00 6f 00  67 00 69 00 65 00 73 00 n.o.l.o. g.i.e.s.
0x040: 20 00 47 00 6d 00 62 00  48 00 12 03 41 00 43 00  .G.m.b. H...A.C.
0x050: 48 00 2d 00 4a 00 54 00  41 00 47 00 12 03 41 00 H.-.J.T. A.G...A.
0x060: 4a 00 30 00 30 00 30 00  30 00 30 00 30 00 02 03 J.0.0.0. 0.0.0...
0x070: 00 00 00 00 00 00 00 00  00 00 00 00 00 00 3d e9 ........ ......=.
VID:     0x0403
PID:     0x6010
Release: 0x0700
Bus Powered: 100 mA
Manufacturer: Alere Technologies GmbH
Product:      ACH-JTAG
Serial:       AJ000000
Checksum      : e93d
Attached EEPROM: 93x46
PNP: 1
Channel A has Mode FIFO
Channel B has Mode UART VCP
AL has 4 mA drive
AH has 4 mA drive
BL has 4 mA drive
BH has 4 mA drive
```

[ach_jtag]: https://github.com/lipro/ach-jtag "The Advanced Communication H-Type JTAG adapter (ACH-JTAG)"
[ach_jtag_architecture_verview_png_thumb]: https://github.com/lipro/ach-jtag/raw/master/doc/images/thumbs/overview_%28dp_chart%29.png "ACH-JTAG : Architecture Overview"
[ach_jtag_architecture_verview_png]: https://github.com/lipro/ach-jtag/raw/master/doc/images/overview_%28dp_chart%29.png "ACH-JTAG : Architecture Overview"
[ach_jtag_jtag_and_swd_layout_at_port_a_png_thumb]: https://github.com/lipro/ach-jtag/raw/master/doc/images/thumbs/jtag_and_swd_layout_at_port_a.png "ACH-JTAG : JTAG and SWD Layout at Port A"
[ach_jtag_jtag_and_swd_layout_at_port_a_png]: https://github.com/lipro/ach-jtag/raw/master/doc/images/jtag_and_swd_layout_at_port_a.png "ACH-JTAG : JTAG and SWD Layout at Port A"
[ach_jtag_uart_layout_at_port_b_png_thumb]: https://github.com/lipro/ach-jtag/raw/master/doc/images/thumbs/uart_layout_%28null_modem%29_at_port_b.png "ACH-JTAG : UART Layout at Port B"
[ach_jtag_uart_layout_at_port_b_png]: https://github.com/lipro/ach-jtag/raw/master/doc/images/uart_layout_%28null_modem%29_at_port_b.png "ACH-JTAG : UART Layout at Port B"
[d2xx_drv]: http://www.ftdichip.com/Drivers/D2XX.htm "D2XX Direct Drivers"
[eagle]: http://www.cadsoft.de/eagle-pcb-design-software/ "CadSoft EAGLE PCB Design Software"
[eeprom]: http://en.wikipedia.org/wiki/EEPROM "Electrically Erasable Programmable Read-Only Memory (EEPROM)"
[flossjtag]: https://github.com/esden/floss-jtag "Free Libre Open-Source/-Hardware JTAG/UART Adapter based on FT2232H chip."
[flyswatter]: http://www.tincantools.com/assets/FLYSWATTER_REV-B.pdf "FLYSWATTER - USB JTAG & RS232"
[ftdi]: http://www.ftdichip.com/ "Future Technology Devices International Ltd."
[ftdi_support]: http://www.ftdichip.com/Support/Utilities.htm "FTDI Utilities"
[ft_prog]: http://www.ftdichip.com/Support/Utilities.htm#FT_Prog "FT_PROG - EEPROM Programming Utility"
[ft_prog_device_tree_achjtag_png_thumb]: https://github.com/lipro/ach-jtag/raw/master/doc/images/thumbs/FT_Prog-device_tree-ACHJTAG.png "FT_PROG : Device Tree"
[ft_prog_device_tree_achjtag_png]: https://github.com/lipro/ach-jtag/raw/master/doc/images/FT_Prog-device_tree-ACHJTAG.png "FT_PROG : Device Tree"
[ft_prog_apply_template_achjtag_png_thumb]: https://github.com/lipro/ach-jtag/raw/master/doc/images/thumbs/FT_Prog-apply_template-ACHJTAG.png "FT_PROG : Apply Template"
[ft_prog_apply_template_achjtag_png]: https://github.com/lipro/ach-jtag/raw/master/doc/images/FT_Prog-apply_template-ACHJTAG.png "FT_PROG : Apply Template"
[ft_prog_template_applied_achjtag_png_thumb]: https://github.com/lipro/ach-jtag/raw/master/doc/images/thumbs/FT_Prog-template_applied-ACHJTAG.png "FT_PROG : Template Applied"
[ft_prog_template_applied_achjtag_png]: https://github.com/lipro/ach-jtag/raw/master/doc/images/FT_Prog-template_applied-ACHJTAG.png "FT_PROG : Template Applied"
[ft_prog_program_device_achjtag_png_thumb]: https://github.com/lipro/ach-jtag/raw/master/doc/images/thumbs/FT_Prog-program_device-ACHJTAG.png "FT_PROG : Program Device"
[ft_prog_program_device_achjtag_png]: https://github.com/lipro/ach-jtag/raw/master/doc/images/FT_Prog-program_device-ACHJTAG.png "FT_PROG : Program Device"
[ft2232h]: http://www.ftdichip.com/Products/ICs/FT2232H.html "FT2232H - Hi-Speed Dual USB UART/FIFO IC"
[jtag]: http://en.wikipedia.org/wiki/JTAG "Joint Test Action Group (JTAG)"
[kicad]: http://www.kicad-pcb.org/ "KiCad EDA Software Suite"
[libftdi]: http://www.intra2net.com/en/developer/libftdi "libFTDI - FTDI USB driver with bitbang mode"
[lipro]: https://github.com/lipro "Li-Pro.Net"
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
