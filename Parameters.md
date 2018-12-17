***TODO: Use same names as in the GUI***

# Number of input ports and reorder buffers
`numInputs` is the number of input ports. It must be a power of two (input ports can have their `ARVALID` tied to `0` if not used).

If `numROB` is `false`, no reorder buffers are instantiated and the input ports can return responses out-of-order. If `numROB` is `true`, reorder buffers of depth `2 ^ reqIdWidth` will be instantiated in front of each input port.

# IO interface widths
There are two classes of parameters: one for the input ports (slave), one for the output port (master).

## Address width
The size of the memory region that can be accessed is defined by the address width of the input ports `reqAddrWidth` and corresponds to `2 ^ reqAddrWidth` bytes. The address width of the output port `memAddrWidth` can be larger; the addresses of the requests that will be sent to the output port range from `memAddrOffset` to `memAddrOffset + 2 ^ reqAddrWidth - 1`.

## ID width
On the input side, `reqIdWidth` affects the maximum number of outstanding reads (`2 ^ reqIdWidth`). If `useROB` is false (see Reorder buffers), `reqIdWidth` corresponds to the width of the `ARID` and `RID` input ports; if `useROB` is `true`, `ARID` will be ignored, `RID` will be tied to zero and reorder buffers of depth `2 ^ reqIdWidth` will be instantiated in front of each input port.
`memIdWidth` controls the width of `ARID` and `RID` on the output port but has no practical impact as the output port currently behaves as an AXI4-Lite port, expecting in-order responses. However, we left this degree of freedom as it is relatively straightforward to write an out-of-order ExternalMemoryArbiter that can make use of the ID fields on the output side.

## Data width
`reqDataWidth` and `memDataWidth` are the width of the `RDATA` signal of input and output ports respectively. They must be powers of two as per AXI4 specifications. `memDataWidth` must be greater or equal than `reqDataWidth`.

# Number of banks
Set by `numReqHandlers`. Must be a power of two.

# Cache parameters
All parameters refer to a single cache bank.
Number of ways: `numCacheWays`. Must be a power of two.
Cache size in bytes, per bank: `cacheSizeBytes`. Must be a power of two. Total cache size is `cacheSizeBytes x numReqHandlers` bytes.
The cache line size is `memDataWidth`.
Resulting number of cache sets: `cacheSizeBytes / ((memDataWidth / 8) / numCacheWays)`. Given that block RAMs have a minimum depth of 512 entries on Xilinx 7 Series, UltraScale and UltraScale+ FPGAs, `cacheSizeBytes` smaller than `memDataWidth/8 x 512 / numCacheWays` will result in block RAM wastage.

The cache size can be artificially reduced at runtime through the profiling port. This allows experimenting with different cache sizes without having to re-synthesize the system every time. `cacheSizeReductionWidth` controls the size of the maximum cache size divider that can be written to address 8 of the profiling port. The effective cache size per bank will be `cacheSizeBytes / (2 ^ cache_divider)`, so if `cacheSizeReductionWidth = 2`, the effective cache sizes that can be selected at runtime are `cacheSizeBytes`, `cacheSizeBytes / 2`, `cacheSizeBytes / 4` and `cacheSizeBytes / 8`.

# MHA parameters

## Hash table-based MHA
`numHashTables` and `numMSHRPerHashTable` should be self-explanatory. `numMSHRPerHashTable` must be a power of two and, on Xilinx FPGAs, it is not worth setting it to less than 512 due to the minimum block RAM depth. If `sameHashFunction` is true, all hash tables will use the same hash function, turning the cuckoo hash table into a set-associative hash table. `mshrAssocMemorySize` represents the size of the stash. Note that, in the current implementation, the maximum number of pending displaced entries is limited to `mshrAssocMemorySize - 4`, where 4 is the length of the MSHR buffer pipeline. In the FPGA'19 paper, we reported `mshrAssocMemorySize - 4` as the stash size. Good values are in the range of 6 to 8; larger values make timing closure at 200 MHz challenging. `mshrAlmostFullRelMargin` can be used to artificially reduce the maximum fraction of used MSHRs; it was initially introduced to limit the number of hash table collisions, we currently do not see any practical interest in setting to a non-zero value.

`numSubentriesPerRow` controls the number of subentry slots per row in the subentry buffer. `subentryAddrWidth` is the address width of the subentry buffer, so the total number of subentry rows is `2 ^ subentryAddrWidth`. `2 ^ subentryAddrWidth` should be larger than `numHashTables x numMSHRPerHashTable`, otherwise it will limit the maximum number of MSHRs that can be simultaneously used, since each MSHR must have at least one subentry row. `nextPtrCacheSize` is the size of the fully-associative cache for the tail addresses of the subentry linked list; higher numbers provide better performance when many MSHRs have multiple rows, but numbers larger than 8 may cause timing issues at 200 MHz. `blockOnNextPtr` can be set to true to simulate a subentry buffer without linked list: for simplicity, a few entries may still end up on a separate row, but we stall any further request at the input of the MSHR as soon as one additional row is allocated for the same MSHR.

## Blocking cache (no MHA)
Set `numHashTables` and `numMSHRPerHashTable` both to `0`.

## Associative MHA
Set `numHashTables = 0`. `numMSHRPerHashTable` will be the total number of associative MSHRs, each with `numSubentriesPerRow` subentries. All other parameters are ignored.

# External memory arbiter/demux
`memMaxOutstandingReads` controls the maximum number of outstanding reads on the output port. It must be a power of two and should be greater or equal to the external memory latency.

**EXPERIMENTAL FEATURES**, not fully tested:
`reordExtMemArbiterQueueDepth`: if not zero, it will instantiate a ReorderingExternalMemoryArbiter, which will prioritize memory requests that are on the same DRAM row. Memory requests are classified according to their DRAM bank (eight, for DDR3) and up to `reordExtMemArbiterQueueDepth` per bank are considered for such prioritization. This feature has been tested on FPGA, but its usefulness was not clear.

`numMemoryPorts`: if not one, increases the number of output ports. Requests are distributed across multiple ports in a round-robin fashion. Tested in simulation but not on the FPGA.