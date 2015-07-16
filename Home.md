The PicoBlaze-Library `L_PicoBlaze` contains hardware modules as well as assembler routines.

## Main features of the hardware components:

 - [auxiliary package](package)
	 - PicoBlaze related constants, records and types
	 - Functions to define a generic PortID to register mapping
	 - Functions for semi-automated bus wiring
	 - Functions to write debug information for simulators and ChipScope to disk
 - Core system:
	 - A generic [address decoder](#pb_addressdecoder) with a registered write path 
	 - A [interrupt controller](#pb_interruptcontroller) with 32 ports and per device error message handling
	 - *TODO: Timer*
 - Accelerators:
	 - multiplier
	 - divider
	 - ...
 - I/O devices for:
	 - GPIO
	 - LCD
	 - Bit-Banging IO
	 - ...
 - I/O adapters for:
	 - Xilinx Dynamic Reconfiguration Port (DRP)
	 - ...

## Main features of the software stack:

 - Core system
	- predefined [register names](registernames) and calling conventions
	- ROM switching, if multiple ROM [pages](pages) are used (up to 32k instructions)
 - Libraries:
	- [Stack](libstack) functions: push, pop, top, ...
	- [Delay](libsleep100mhz) functions: sleep from nanoseconds to seconds
	- [Co-routines](libthread) (lightweight threads)
 - I/O routines to communicate with the hardware modules:
	- I²C
	- SPI
	- OneWire (OW)
	- LCD
	- UART
 - Device routines implement special protocols like:
	- Terminal
	- PCA9548 (I²C switch)
	- SI570 (external, programmable clock source)
	- 7-Series GTX transceiver
