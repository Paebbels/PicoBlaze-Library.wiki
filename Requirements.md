## Table of Content:
 - [Dependencies](#dependencies)
	1. [Pile of Cores](#pile-of-cores-poc)
	2. [Open PicoBlaze Assembler](#open-picoblaze-assembler-opbasm)
 - [Common Requirements](#common-requirements)
	1. [Additional Requirements on Linux](#additional-requirements-on-linux)
	2. [Additional Requirements on Windows](#additional-requirements-on-windows)
 - [Optional Tools](#optional-tools)
	4. [For Linux](#for-linux)
	5. [For Windows](#for-windows)

------

### Dependencies

The PicoBlaze Library depends on [**The PoC-Library**][poc], a platform independent HDL library, and
the [**Open PicoBlaze Assembler**][opbasm], a free and freature rich assembler for the PicoBlaze
processor. Both dependencies are available as GitHub repositories and can be downloaded via by `git clone` command. Alternatively, zip-files are offered by GitHub to download the latest `master` branches.


##### Pile of Cores (PoC)

[The PoC-Library][poc] is used for it's common VHDL packages to extend VHDL's `std` and `IEEE` packages with addition enums, records and functions. The PicoBlaze-Library uses PoC's generic modules like FIFOs, synchronizers and arithmetic units to wrap them into PicoBlaze device or PicoBlaze accelerators. It also uses PoC's I/O modules like the I²C, OneWire or MDIO controller.


##### Open PicoBlaze Assembler (opbasm)

The [Open PicoBlaze Assembler][opbasm] is a free platform independent Assembler for the PicoBlaze processor. It offers several additional features compared to KCPSM6.exe. The PicoBlaze-Library uses the following key features:

 - optimization:
	- unreachable code identification
	- unreachable code removal 
 - pragmas:
	- user defined pragmas are used to mark code regions as functions
 - pre-processing:
	- opbasm supports assembler file pre-processing by m4

 [poc]:      https://github.com/VLSI-EDA/PoC
 [opbasm]:   https://github.com/kevinpt/opbasm


### Common Requirements:

 - Synthesis tool chains:
     - Xilinx ISE 14.7 or
     - Xilinx Vivado 2014.x or
 - Simulation tool chains:
     - Xilinx ISE Simulator 14.7 or
     - Xilinx Vivado Simulator 2014.x or
 - Programming languages and runtimes:
	- [Python 3][python] (&ge; 3.4):
	     - [colorama][colorama]
 - Assembler tool chains:
	 - KCPSM6.exe
	 - [Open PicoBlaze Assembler][opbasm] (opbasm)

 [python]:   https://www.python.org/downloads/
 [colorama]: https://pypi.python.org/pypi/colorama
 [opbasm]:   https://github.com/kevinpt/opbasm

##### Additional Requirements on Linux:
 - m4 macro pre-processor
 - Debian specific:
	- bash is configured as `/bin/sh` ([read more](https://wiki.debian.org/DashAsBinSh))  
      `dpkg-reconfigure dash`


##### Additional Requirements on Windows:

 - PowerShell 4.0 ([Windows Management Framework 4.0][wmf40])
    - Allow local script execution ([read more][execpol])  
      `PS> Set-ExecutionPolicy RemoteSigned`
    - PowerShell Community Extensions 3.2 ([pscx.codeplex.com][pscx])
 - m4 macro pre-processor

 [wmf40]:   http://www.microsoft.com/en-US/download/details.aspx?id=40855
 [execpol]: https://technet.microsoft.com/en-us/library/hh849812.aspx
 [pscx]:    http://pscx.codeplex.com/

### Optional Tools:


##### For Linux:
 - [Generic Colouriser][grc] (grc) &ge;1.9
	 - Git repository on GitHub -> [https://github.com/garabik/grc](https://github.com/garabik/grc)
	 - *.deb package for Debian -> [http://kassiopeia.juls.savba.sk/~garabik/software/grc/](http://kassiopeia.juls.savba.sk/~garabik/software/grc/)

 [grc]:     http://kassiopeia.juls.savba.sk/~garabik/software/grc.html


##### For Windows:
 - [posh-git][posh_git] - PowerShell integration for Git  
   Installing posh-git with PsGet package manager: `Install-Module posh-git`
 
 [posh_git]: https://github.com/dahlbyk/posh-git
 

## See also

 - [Download](Download)
 - [Installation](Installation)
 - [Change Log](Changes)
