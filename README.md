# AHB to APB Bridge – UVM Verification Environment

A SystemVerilog/UVM 1.2 testbench that verifies a generic AHB slave interface
(`gen_ahb_slvif`) acting as an AHB-to-APB bridge. An AHB agent drives burst
transfers into the bridge, a passive APB agent watches the peripheral side, and
a scoreboard checks that addresses and data match on both sides.

Live playground: <https://edaplayground.com/x/MRXx>

## Directory structure

```
AHB_TO_APB_BRIDGE/
├── rtl/
│   └── gen_ahb_slvif.sv          # DUT: generic AHB slave interface / AHB-to-APB bridge
├── tb/
│   ├── top/
│   │   └── tb_top.sv             # Top module: clock/reset, DUT + memory, config_db, run_test
│   ├── interfaces/
│   │   ├── ahb_interface.sv      # AHB signals + protocol assertions
│   │   └── apb_interface.sv      # APB signals
│   ├── ahb_agent/                # Active AHB agent
│   │   ├── ahb_sequence_item.sv
│   │   ├── ahb_sequence.sv       # INCR4 word write followed by read-back
│   │   ├── ahb_sequencer.sv
│   │   ├── ahb_driver.sv
│   │   ├── ahb_monitor.sv
│   │   └── ahb_agent.sv
│   ├── apb_agent/                # Passive APB agent
│   │   ├── apb_sequence_item.sv
│   │   ├── apb_monitor.sv
│   │   └── apb_agent.sv
│   ├── env/
│   │   ├── ahb_apb_scoreboard.sv # AHB vs APB address / write-data / read-data check
│   │   ├── subscriber.sv         # Functional coverage (my_coverage)
│   │   └── ahb_apb_environment.sv
│   ├── test/
│   │   └── ahb_apb_test.sv       # Runs ahb_sequence, prints TEST PASS / FAIL
│   └── models/
│       └── ahb_memory_model.sv   # APB-side memory (module mem), 256 x 32-bit
└── sim/
    └── run.do                    # Aldec Riviera-PRO run + coverage report script
```

## Architecture

```
            ┌────────────── ahb_apb_test ───────────────┐
            │   ahb_apb_environment                      │
            │   ┌─────────── ahb_agent ──────────┐       │
            │   │ sequencer → driver   monitor ──┼──┬──► scoreboard ◄──┐
            │   └──────────────┬─────────▲───────┘  └──► coverage  ◄──┤
            │                  │         │                             │
            │   apb_agent (passive):  apb_monitor ───────────────────┘
            └──────────────────┼─────────┼─────────────────▲─────────┘
                               ▼         │                 │
                      ahb_interface ── gen_ahb_slvif ── apb_interface ── mem
```

## What the test does

1. `ahb_sequence` sends an **INCR4, word-sized write** (4 beats) to a random
   word-aligned address in `0x00–0xFF`.
2. It then sends an **INCR4 read** from the same address.
3. The scoreboard compares:
   - AHB `haddr` vs APB `paddr`
   - AHB `hwdata[]` vs APB `pwdata[]` (write)
   - AHB `hrdata[]` vs APB `prdata[]` (read)
4. `ahb_interface.sv` checks AHB protocol assertions (HTRANS during valid
   transfer, HWRITE/HADDR stable while HREADY is low, HSIZE ≤ word).
5. `my_coverage` samples AHB, APB and address-mapping covergroups.

## Running

### EDA Playground
Open <https://edaplayground.com/x/MRXx>, pick **Synopsys VCS** with **UVM 1.2**, and click **Run**.

### Synopsys VCS (local)
All `` `include `` lines use bare file names, so pass every source folder with `+incdir+`:

```sh
vcs -full64 -sverilog -timescale=1ns/1ns -ntb_opts uvm-1.2 \
    +incdir+tb/interfaces +incdir+tb/ahb_agent +incdir+tb/apb_agent \
    +incdir+tb/env +incdir+tb/test +incdir+tb/models \
    rtl/gen_ahb_slvif.sv tb/top/tb_top.sv
./simv +UVM_TESTNAME=ahb_apb_test
```

### Aldec Riviera-PRO
Compile the same two files with the same include directories, then use
`sim/run.do` to run and print the coverage report.

## Expected result

```
----ASSERTION PASS----  HSIZE is within the maximum allowed size
----ASSERTION PASS----  HWRITE is stable when HREADY is low
----ASSERTION PASS----  HADDR is stable  when HREADY was low
----ASSERTION PASS----  HTRANS is NONSEQ or SEQ during valid transfer
...
[SCOREBOARD] Comparing: hwdata[0]=d4, pwdata[0]=d4      (x4 beats)
[SCOREBOARD] Comparing: hrdata[0]=d4, prdata[0]=d4      (x4 beats)
----           TEST PASS           ----
UVM_ERROR :    0
UVM_FATAL :    0
```
(Data values are random per seed.)

## Fixes made during bring-up

| File | Problem | Fix |
|---|---|---|
| `tb/interfaces/ahb_interface.sv` | `Error-[IASCDNM] Inferred clock mismatch`: a `@(posedge clk)` property was asserted inside `always @(negedge clk)` | Block changed to `always @(posedge clk)` |
| `tb/ahb_agent/ahb_driver.sv` | Race with the DUT: blocking assignments right at the clock edge made the bridge latch each address one cycle early, so APB data was shifted by one beat | Bus signals driven with non-blocking `<=` |
| `tb/ahb_agent/ahb_monitor.sv` | Waited for 4 `SEQ` beats in a 4-beat burst (which has only 3), so the read burst was swallowed and never checked | Each beat sampled at the clock edge where `hready` is high (`wait_for_data()`) |
| `tb/interfaces/ahb_interface.sv` | HSIZE assertion ran at the first clock edge while `hsize` was still `X` | Checked on the first real transfer (`htrans != IDLE`); PASS message corrected |

## Current scope / limitations

- Only INCR4 word transfers are supported end to end: the driver sets the burst
  length only for INCR4, and the monitors treat any other burst as a single transfer.
- The protocol assertions in `ahb_interface.sv` are each checked once (first
  occurrence), not on every cycle.
- RETRY / ERROR responses are supported by the DUT but not exercised
  (`retry_enable = 0`, `xfer_error_access = 0`).
