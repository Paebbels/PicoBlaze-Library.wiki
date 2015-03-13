#summary A generic address decoder for PicoBlaze devices.

= pb`_`!AddressDecoder =

[https://code.google.com/p/picoblaze-library/source/browse/vhdl/IO%20Adapter/pb_AddressDecoder.vhdl Browse Source Code]

pb`_`!AddressDecoder is a generic address decoder for the !PicoBlaze. It decoder a
given _PortID_ and _Strobe_ signal. If these signals match the values from the
predefined data structure _ADDRESS_MAPPING_ a new set of strobes and addresses is
emitted by the module. All signals needed for a write operation are registered for
one cycle as described by Ken Chapman.

As described [Package here], the _ADDRESS_MAPPING_ data structure defines a mapping
from global registers (PortIDs) to the device's internal registers.

== Dependencies ==

<code language=vhdl>
library IEEE;
use     IEEE.STD_LOGIC_1164.all;
use     IEEE.NUMERIC_STD.all;
 
library PoC;
use     PoC.utils.all;
use     PoC.vectors.all;
use     PoC.io.all;
 
library L_PicoBlaze;
use     L_PicoBlaze.pb.all;</code>
== Entity ==

<code language=vhdl>
entity PicoBlaze_AddressDecoder is
  generic (
    ADDRESS_MAPPING         : T_PB_ADDRESS_MAPPING
  );                        
  port (                    
    Clock                   : in  STD_LOGIC;
    Reset                   : in  STD_LOGIC;
                            
    -- PicoBlaze interface  
    In_WriteStrobe          : in  STD_LOGIC;
    In_WriteStrobe_K        : in  STD_LOGIC;
    In_ReadStrobe           : in  STD_LOGIC;
    In_Address              : in  T_SLV_8;
    In_Data                 : in  T_SLV_8;
    Out_WriteStrobe         : out  STD_LOGIC;
    Out_ReadStrobe          : out  STD_LOGIC;
    Out_WriteAddress        : out  T_SLV_8;
    Out_ReadAddress         : out  T_SLV_8;
    Out_Data                : out  T_SLV_8
  );
end entity;</code>