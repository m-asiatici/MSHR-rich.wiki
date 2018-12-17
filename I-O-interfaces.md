# Interfaces list
- one AXI-Lite slave for control and profiling
- _numInputs_ AXI4 (not fully compliant, see later) slaves, read-only, to be connected to the accelerators
- one AXI4 master, read-only, to be connected to the DDR memory

# Input ports AXI4 support
If _useROB_ is disabled, the ports are essentially AXI4 lite augmented with the ID fields (`ARID` and `RID`). If _useROB_ is enabled, the ports only support the AXI4 lite functionalities and the ID fields will be ignored. In both cases, all the other fields that are not in AXI4 lite are ignored (`ARLEN`, `ARSIZE`, `ARBURST`, `ARLOCK`, `ARCACHE`, `ARPROT`). In practice, the input accelerators should always have `ARLEN = 0`, `ARSIZE = log2(reqAddrWidth/8)`. **Beware that no errors are returned if the requirements are not satisfied!**

# Profiling interface
Use the functions defined in `fpgamshr.h`. ***TODO: add full documentation of read and write address spaces.***