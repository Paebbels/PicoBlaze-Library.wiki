------
# Table of Content:
 1. [Dependencies](#1-dependencies)
 2. [Common Requirements](#2-common-requirements)
	1. [Additional Requirements on Linux](#2-1-additional-requirements-on-linux)
	2. [Additional Requirements on Windows](#2-2-additional-requirements-on-windows)
 3. [Optional Tools](#3-optional-tools)
	4. [Optional Tools for Linux](#3-1-optional-tools-for-linux)
	5. [Optional Tools for Windows](#3-2-optional-tools-for-windows)
 4. [See also](#4-see-also) 

------

### 1. Dependencies

The PicoBlaze Library depends on the [**PoC-Library**][poc], a platform independent HDL library, and
the [**Open PicoBlaze Assembler**][opbasm], a free and freature rich assembler for the PicoBlaze
processor. Both dependencies are available as GitHub repositoriesand can be downloaded via `git clone`.
See section [Integrating PicoBlaze Library into projects](#4-integrating-picoblaze-library-into-projects)
for more details.

 [poc]: https://github.com/VLSI-EDA/PoC

### 2. Common Requirements:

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

##### 2.1 Additional Requirements on Linux:
 - m4 macro pre-processor
 - Debian specific:
	- bash is configured as `/bin/sh` ([read more](https://wiki.debian.org/DashAsBinSh))  
      `dpkg-reconfigure dash`


##### 2.2 Additional Requirements on Windows:

 - PowerShell 4.0 ([Windows Management Framework 4.0][wmf40])
    - Allow local script execution ([read more][execpol])  
      `PS> Set-ExecutionPolicy RemoteSigned`
    - PowerShell Community Extensions 3.2 ([pscx.codeplex.com][pscx])
 - m4 macro pre-processor

 [wmf40]:   http://www.microsoft.com/en-US/download/details.aspx?id=40855
 [execpol]: https://technet.microsoft.com/en-us/library/hh849812.aspx
 [pscx]:    http://pscx.codeplex.com/

### 3. Optional Tools:


##### 3.1 Optional Tools for Linux:
 - [Generic Colouriser][grc] (grc) &ge;1.9
	 - *.deb package for Debian -> [http://kassiopeia.juls.savba.sk/~garabik/software/grc/](http://kassiopeia.juls.savba.sk/~garabik/software/grc/)
	 - Git repository on GitHub -> [https://github.com/garabik/grc](https://github.com/garabik/grc)

 [grc]:     http://kassiopeia.juls.savba.sk/~garabik/software/grc.html

##### 3.2 Optional Tools for Windows:
 - [posh-git][posh_git] - PowerShell integration for Git  
   Installing posh-git with PsGet package manager: `Install-Module posh-git`
 
 [posh_git]: https://github.com/dahlbyk/posh-git
 



## 4. See also

 - [Download](Download)
 - [Installation](Installation)
