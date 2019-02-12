# Interfaces list
- one AXI-Lite slave for control and profiling
- _numInputs_ AXI4 (not fully compliant, see later) slaves, read-only, to be connected to the accelerators
- one AXI4 master, read-only, to be connected to the DDR memory

# Input ports AXI4 support
If _useROB_ is disabled, the ports are essentially AXI4 lite augmented with the ID fields (`ARID` and `RID`). If _useROB_ is enabled, the ports only support the AXI4 lite functionalities and the ID fields will be ignored. In both cases, all the other fields that are not in AXI4 lite are ignored (`ARLEN`, `ARSIZE`, `ARBURST`, `ARLOCK`, `ARCACHE`, `ARPROT`). In practice, the input accelerators should always have `ARLEN = 0`, `ARSIZE = log2(reqAddrWidth/8)`. **Beware that no errors are returned if the requirements are not satisfied!**

# Profiling interface

## Write memory map
* Address 0
  * Bit 0: write 1 to clear reset all performance counters
  * Bit 1: write 1 to take a snapshot of all performance counters. Make sure to take a snapshot before reading the counters!
  * Bit 2: write 1 to invalidate the entire cache
  * Bit 3: write 1 to enable the cache (cache, if present, is enabled by default)
  * Bit 4: write 1 to disable the cache
* Address 8: cache size divider. The effective cache size will be `(cache size in bytes) x (number of banks) / (2 ^ log_2_cache_divider)`. The maximum valid `log_2_cache_divider` is currently 3, yielding a divider of 8. Get in touch with us if you want to increase this value.
* Address 16: maximum allowed number of MSHRs per bank.

## Read memory map
 ***TODO***

For now, use the functions defined in `fpgamshr.h`.

## Disabling profiling
Profiling can be disabled by setting `enable = false` in the `Profiling` object in `src/main/scala/profiling/Profiling.scala`. Disabling profiling saves about 10k slices. The area numbers mentioned in the paper refer to a memory system with profiling disabled.