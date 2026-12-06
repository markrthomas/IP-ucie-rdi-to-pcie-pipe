
# UCIe RDI to PCIe PIPE Bridge

<!-- hardware-use-disclaimer -->
> **Disclaimer: not for use in real hardware as is.** This repository is a design-verification
> and research project. Its RTL, testbenches and models are based on UCIe (UCIe Consortium), PCI Express (PCI-SIG) and the Intel PIPE specification. It must not be used
> in a real hardware project (silicon, FPGA or any shipping product) unless that project meets the
> requirements of those standards: obtaining the specifications under their terms, and any
> membership, licensing, compliance or conformance testing and certification the standards
> bodies require. Passing the tests here does not establish compliance with any standard. The
> material is provided as is, without warranty of any kind.

A production-grade SystemVerilog hardware bridge that converts UCIe 1.0 RDI (Reduced Die-to-Die Interface) signals to PCIe Gen 4 PIPE format. Designed for Verilator simulation with comprehensive verification, CRC support, and formal assertions.

## Features

✅ **Dual Clock Domain Support**: Safe synchronization between RDI (100 MHz) and PIPE (150 MHz) clocks  
✅ **4-Lane Configuration**: Fully parameterized design supporting configurable lane counts  
✅ **Elastic Buffering**: 16-entry FIFOs per lane to absorb frequency variations  
✅ **CRC32 Calculation**: Polynomial-based error detection with configurable enable  
✅ **Flow Control**: Complete ready/valid handshaking with backpressure  
✅ **Error Handling**: Per-lane error signals safely synchronized across domains  
✅ **Metastability Hardening**: Dual-flop synchronizers and Gray code pointer crossing  
✅ **Simulation monitors**: CDC-oriented checks and per-lane transfer statistics (`ucie_rdi_to_pcie_pipe_bridge_assertions.sv`)  
✅ **Verilator Compatible**: Clean SystemVerilog with no vendor-specific constructs  

## Project Structure

```
IP-ucie-rdi-to-pcie-pipe/
├── ucie_rdi_to_pcie_pipe_bridge.sv          # Canonical RTL (main design + CRC)
├── ucie_rdi_to_pcie_pipe_bridge_assertions.sv # CDC monitors and transfer statistics
├── tb_ucie_rdi_to_pcie_pipe_bridge.sv       # Smoke stimulus testbench
├── tb_ucie_rdi_to_pcie_pipe_scoreboard.sv   # Reference scoreboard (self-checking sim)
├── sim_top.sv                               # Sim top for VCS/Questa/Xcelium (#-based clocks)
├── sim_main.cpp                             # Verilator C++ top (clocks + reset)
├── constraints/                             # Example CDC timing placeholders (XDC / SDC)
├── CHANGELOG.md                             # Semantic versioning history (reusable IP)
├── src/
│   └── ucie_rdi_to_pcie_pipe_bridge.sv     # Thin `include wrapper (EDA project convention)
├── test/
│   ├── ucie_rdi_to_pcie_pipe_bridge_assertions.sv # Thin `include wrapper
│   ├── tb_ucie_rdi_to_pcie_pipe_bridge.sv         # Thin `include wrapper
│   ├── sim_top.sv                                 # Thin `include wrapper
│   └── uvm/                                       # VCS/UVM 1.2 environment
├── doc/                                     # Layout consistency directory
├── Makefile                                 # Multi-simulator support (uses root files)
├── README.md                                # This file
├── LICENSE                                  # MIT License
└── docs/
    ├── architecture.md                      # Detailed design documentation
    ├── interface_spec.md                    # Integration contract (parameters, reset, PIPE rules)
    ├── uvm_verification.md                  # UVM architecture, scope, and closure plan
    └── verification_plan.md                 # Test and assertion strategy
```

> **Note:** `make verilator`, `make regress`, `make regress_cov`, `make lint`, and `make verilator_debug` use the root-level `.sv` files directly. The `src/` and `test/` subdirectory copies are thin `` `include `` wrappers for EDA tools (Vivado, etc.) that prefer a `src/`/`test/` layout; they resolve their includes relative to their own directory so Vivado-style project trees work correctly.

### Reusable IP delivery

| Artifact | Purpose |
|----------|---------|
| `ucie_rdi_to_pcie_pipe_bridge.sv` | Sole synthesizable block for integration |
| `docs/interface_spec.md` | Parameters, reset, handshake rules, PIPE stability caveat |
| `CHANGELOG.md` | Semantic version history (current release **v1.0.4**) |
| `constraints/example.{xdc,sdc}` | CDC timing **templates** — replace placeholders and sign off in your flow |
| `make regress` | Release gate: lint + Verilator smoke (scoreboard + CRC/FIFO tests) |
| `make regress_cov` | Optional: lint + Verilator coverage (`obj_dir_cov/coverage.dat`; `coverage.info` if `verilator_coverage` on PATH) |
| `make regress_nl1` | Optional: lint + **NUM_LANES=1** smoke (**assertions-only**, `obj_dir_nl1/`) |
| `test/uvm/` | Manual VCS/UVM 1.2 environment for TX-path UVM stimulus and future coverage closure |

Tag releases with e.g. `git tag -a v1.0.4 -m "Release v1.0.4"` after validating `make regress`.

This repo's `make` targets follow the cross-repo convention in
[`DV_STANDARDS.md`](DV_STANDARDS.md); underscore targets (`regress_cov`, etc.)
also have hyphenated aliases (`regress-cov`, etc.) for consistency with sibling
repos.

## Architecture Overview

### Block Diagram

```
┌─────────────────────────────────────────────────────────────────┐
│                    UCIe RDI -> PIPE Bridge                      │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  RDI Clock Domain          CDC Crossing       PIPE Clock Domain │
│       100 MHz                                        150 MHz    │
│         |                                              |        │
│    [INPUT]                                         [OUTPUT]     │
│      |                                               |          │
│  ┌─────────┐    ┌──────────────┐    ┌──────────┐                │
│  │ Elastic │    │ Gray Code    │    │ Reg Out  │                │
│  │  FIFO   ├──→ │ Synchronizer ├──→ │  Stage   ├──→ [PIPE Out]  │
│  │ (16-ent)│    │ (2-flop)     │    │  [CRC]   │                │
│  └─────────┘    └──────────────┘    └──────────┘                │
│      |                                      |                   │
│  [FLOW CTL] ←────────────────────── [READY]                     │
│   (per lane)                         (synced)                   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘

Per-Lane Data Path (Replicated for 4 Lanes):
  RDI: 16-bit data  →  Buffer  →  Gray Sync  →  32-bit PIPE out
```

### Key Components

#### 1. Elastic Buffer (RDI Clock Domain)
- **Purpose**: Absorbs clock frequency differences between domains
- **Capacity**: 16 entries per lane (configurable)
- **Implementation**: Dual-pointer circular buffer
- **Signals**: 
  - Full flag: Asserts when buffer at capacity
  - Empty flag: Asserts when no data
  - Write pointer: Increments on valid+ready transaction

#### 2. Clock Domain Crossing (CDC)
- **Method**: Gray code pointer synchronization
- **Stages**: 2-flop pipeline for metastability settling
- **Direction**: RDI write pointers → PIPE clock domain
- **Safety**: No direct cross-domain data paths, pointers only

#### 3. Output Register Stage (PIPE Clock Domain)
- **Purpose**: Provides registered outputs for timing closure
- **Function**: Muxes data from RDI buffer using synchronized pointers
- **Latency**: 2-3 cycles typical (CDC + pipeline)

#### 4. CRC32 Computation
- **Polynomial**: x³² + x²⁶ + x²³ + x²² + x¹⁶ + x¹² + x¹¹ + x¹⁰ + x⁸ + x⁷ + x⁵ + x⁴ + x² + x + 1
- **Residue**: 0x1704_7432 (when CRC matches expected value)
- **Controllable**: Per-lane enable signal
- **Output**: Per-lane CRC error flag

## Interface Specifications

### Input Signals (RDI Clock Domain)

| Signal | Width | Direction | Description |
|--------|-------|-----------|-------------|
| `rst_n` | 1 | Input | Asynchronous active-low reset |
| `rdi_clk` | 1 | Input | RDI clock (100 MHz typical) |
| `rdi_valid[NUM_LANES-1:0]` | NUM_LANES | Input | Valid signal per lane |
| `rdi_data[NUM_LANES*16-1:0]` | NUM_LANES*16 | Input | Data per lane (16-bit) |
| `rdi_error[NUM_LANES-1:0]` | NUM_LANES | Input | Error flag per lane |
| `crc_enable[NUM_LANES-1:0]` | NUM_LANES | Input | Enable CRC per lane |

### Output Signals (RDI Clock Domain)

| Signal | Width | Description |
|--------|-------|-------------|
| `rdi_ready[NUM_LANES-1:0]` | NUM_LANES | Ready signal (buffer not full) |
| `rdi_flow_ctrl[NUM_LANES-1:0]` | NUM_LANES | Flow control (asserts when full) |

### Output Signals (PIPE Clock Domain)

| Signal | Width | Direction | Description |
|--------|-------|-----------|-------------|
| `pipe_clk` | 1 | Input | PIPE clock (150 MHz typical) |
| `pipe_valid[NUM_LANES-1:0]` | NUM_LANES | Output | Valid signal per lane |
| `pipe_data[NUM_LANES*32-1:0]` | NUM_LANES*32 | Output | Data per lane (32-bit) |
| `pipe_error[NUM_LANES-1:0]` | NUM_LANES | Output | Synchronized error flag |
| `pipe_ready[NUM_LANES-1:0]` | NUM_LANES | Input | Ready signal (backpressure) |
| `crc_error[NUM_LANES-1:0]` | NUM_LANES | Output | CRC validation error |

## Parametrization

```systemverilog
module ucie_rdi_to_pcie_pipe_bridge #(
    parameter int NUM_LANES = 4,           // Number of lanes (default 4)
    parameter int RDI_DATA_WIDTH = 16,     // RDI data width per lane
    parameter int PIPE_DATA_WIDTH = 32,    // PIPE data width per lane
    parameter int BUFFER_DEPTH = 16        // FIFO depth per lane
)
```

All parameters are compile-time configurable for design flexibility.

## Simulation Environments

### Verilator (Open Source - Recommended)

#### Installation
```bash
sudo apt-get install verilator
```

#### Compilation & Simulation
```bash
# Basic simulation
make verilator

# Debug with detailed tracing
make verilator_debug

# View waveforms: runs the smoke test with a fresh random seed (Test 11 traffic;
# SEED=<n> replays), then opens GTKWave with the curated signal layout, grouped by
# clock/reset, RDI TX, PIPE TX, PIPE RX, RDI RX, CRC, zoomed to fit
make wave
```

Output: `obj_dir/dump.vcd` (GTKWave compatible), opened with `test/tb_ucie_rdi_to_pcie_pipe_bridge.gtkw`

If both `verilator` and `verilator_bin` are on your `PATH`, the Makefile prefers `verilator_bin` so the bundled wrapper can provide a consistent `VERILATOR_ROOT` and runtime support files.

**Verilator note:** Release 4.x ignores `#` delays in SystemVerilog. This project drives `rdi_clk`, `pipe_clk`, and `rst_n` from `sim_main.cpp` when using `make verilator`. For VCS/Questa/Xcelium, `make simv` / `make questa` / `make xsim` use top module `sim_top`, which generates clocks with delays in `sim_top.sv`.

### Synopsys VCS

```bash
# Full compilation with debug
make simv

# Or manually:
vcs -sverilog -debug_all -cm line+tgl ucie_rdi_to_pcie_pipe_bridge.sv ucie_rdi_to_pcie_pipe_bridge_assertions.sv tb_ucie_rdi_to_pcie_pipe_scoreboard.sv tb_ucie_rdi_to_pcie_pipe_bridge.sv
./simv -gui
```

Supports coverage with `-cm` flags (line, toggle, branch)

### Mentor ModelSim/QuestaSim

```bash
# Using Makefile
make questa

# Or manually:
vlog -sv ucie_rdi_to_pcie_pipe_bridge.sv ucie_rdi_to_pcie_pipe_bridge_assertions.sv tb_ucie_rdi_to_pcie_pipe_scoreboard.sv tb_ucie_rdi_to_pcie_pipe_bridge.sv
vsim -c tb_ucie_rdi_to_pcie_pipe_bridge -do "run -all; quit"
```

### Cadence Xcelium

```bash
# Using Makefile
make xsim

# Or manually:
xmvlog -sv ucie_rdi_to_pcie_pipe_bridge.sv ucie_rdi_to_pcie_pipe_bridge_assertions.sv tb_ucie_rdi_to_pcie_pipe_scoreboard.sv tb_ucie_rdi_to_pcie_pipe_bridge.sv
xmsim tb_ucie_rdi_to_pcie_pipe_bridge
```

### Synopsys VCS UVM

The UVM environment lives under `test/uvm/` and is documented in `docs/uvm_verification.md`. It currently targets VCS/UVM 1.2 and focuses on TX-path smoke stimulus:

```bash
cd test/uvm
make -f Makefile.vcs compile
make -f Makefile.vcs run
```

| UVM capability | Current status |
|----------------|----------------|
| Active RDI TX agent | Drives sequence items through `ucie_rdi_if` |
| Passive PIPE TX monitor | Captures accepted PIPE beats |
| Scoreboard | Per-lane queueing and lower-16-bit data compare |
| RX path | Wired idle, not checked |
| CRC | Disabled in UVM top |
| Assertions | CDC assertions/statistics compiled into the UVM top |
| Coverage | Not yet implemented |

### Xilinx Vivado

1. Create new RTL project
2. Add source files:
  - `src/ucie_rdi_to_pcie_pipe_bridge.sv`
  - `test/ucie_rdi_to_pcie_pipe_bridge_assertions.sv` (optional, for simulation)
  - `tb_ucie_rdi_to_pcie_pipe_scoreboard.sv` (optional — reference self-checking sim)
  - `test/tb_ucie_rdi_to_pcie_pipe_bridge.sv`
  - `test/sim_top.sv` (simulation top — instantiates the testbench with internal clocks)
3. Set simulation top to `sim_top` → Run Behavioral Simulation

When using the root testbench file directly instead of `test/tb_*.sv`, add `tb_ucie_rdi_to_pcie_pipe_scoreboard.sv` from the repo root so `sim_top` compiles.

## Test Coverage

The testbench (`tb_ucie_rdi_to_pcie_pipe_bridge.sv`) is a smoke suite with dual asynchronous clocks (100 MHz RDI / 150 MHz PIPE):

1. **Single-lane transfer** — one beat on lane 0  
2. **Multi-lane transfer** — simultaneous valid on all lanes  
3. **PIPE backpressure** — `pipe_ready` low then high while pushing data  
4. **Error flag** — `rdi_error` on one lane  
5. **Sustained traffic** — repeated multi-lane bursts  
6. **FIFO stress** — multi-lane push with PIPE stalled until RDI shows full; then drain (scoreboard)  
7. **CRC lane 0** — `crc_enable[0]` with a TB mirror of the DUT CRC; continuous check vs `crc_error[0]` while enabled  
8. **Randomized transactions** — 8 beats (`$urandom`-driven lane mask, data, and error) exercised through the same scoreboard/CDC checks as the directed scenarios above  

Simulation ends at **`rdi_cycle == 430`** (Verilator `sim_main.cpp` time budget unchanged).

The **assertion helper module** is instantiated in the testbench. It emits `$warning` on suspect RDI data/error changes while `rdi_valid` is held, and prints **per-lane transfer counts** at end of simulation via `print_statistics()`. It does not enforce PIPE data hold while valid (the bridge may refresh outputs when valid and not ready). Per-lane `Errors` in the stats count **cycles** with `*_error` asserted, not necessarily error beats—see `docs/verification_plan.md`.

### Verification Status

| Metric | Result | Notes |
|--------|--------|-------|
| **Line Coverage** | 95.80% overall | Generated by `make regress_cov` / `coverage.info` in this workspace; FIFO source is 100%, bridge source is 95.24% |
| **Scoreboard** | PASS | All 4 lanes verified for data integrity and error propagation |
| **CDC Monitors** | PASS | No stability or synchronization warnings |
| **Lint** | CLEAN | Verilator `-Wall` (RTL, assertions, and testbenches) |

The **scoreboard** (`tb_ucie_rdi_to_pcie_pipe_scoreboard.sv`) checks each PIPE accepted beat against the RDI-side queue for that lane and ends simulation with `$fatal` on mismatch; successful runs print `[SCOREBOARD] PASS`.

## Design Highlights

### Metastability Protection ✓
- Double-flop synchronizer for pointer crossing
- Gray code prevents multibit errors
- Proper setup/hold slack allocation

### Zero Data Loss ✓
- Elastic buffering absorbs frequency variations
- No FIFO overflow conditions possible
- Backpressure propagates correctly

### Scalability ✓
- Parameterized for 1-N lanes
- Data widths configurable at compile time
- Buffer depth adjustable per application

### Timing ✓
- CDC crossing isolated from combinational paths
- Output registered for timing closure
- No critical paths across clock domains

### Verification ✓
- Smoke tests with dual clocks and backpressure (incl. FIFO stress + CRC lane‑0 model vs `crc_error`)
- Reference scoreboard (self-checking data/error per lane)
- CDC monitor (RDI stability checks + transfer statistics)
- RTL + TB lint via `make lint` (Verilator); release gate `make regress`; optional **`make regress_cov`**

## Performance Characteristics

### Latency
- **RDI → PIPE**: 3-4 cycles nominal (includes CDC)
- **PIPE → RDI**: 3-4 cycles nominal (same FIFO CDC structure in reverse direction)
- **Backpressure**: 1-2 cycles for flow control propagation

### Throughput
- **Theoretical Max**: 4 lanes × 150 MHz = 4.8 Gbps (PIPE side)
- **Actual**: Limited by RDI clock (100 MHz nominal)
- **Buffer**: 16 entries per lane, 256 bits total

### Clock Domain Isolation
- **PIPE Clock Independence**: RDI failures don't affect PIPE outputs
- **Reset**: Asynchronous, affects both domains
- **Data Paths**: Bidirectional transport: TX `RDI -> PIPE`, RX `PIPE -> RDI`

## Future Enhancements

1. **Protocol-specific sideband support**: Extend beyond data/error transport for additional UCIe or PIPE sideband semantics
2. **Advanced CRC**: Configurable polynomials, per-field CRC
3. **Adaptive Buffering**: Dynamic FIFO sizing based on frequency delta
4. **Protocol Wrappers**: Add UCIe/PCIe frame formatting
5. **Performance Monitoring**: Built-in latency and throughput counters
6. **Power Management**: Clock gating for idle lanes
7. **Formal Verification**: Formal property checks (yosys/SMT)
8. **AXI Wrapper**: Optional AXI4 streaming interface

## Future Enhancements Schedule
- **Targeted at the week of 15 Sept. 2026

## Troubleshooting

### Simulation Won't Compile
```bash
# Ensure SystemVerilog support
verilator --version

# Check for syntax errors
verilator --lint-only ucie_rdi_to_pcie_pipe_bridge.sv
```

### No Data Appearing on PIPE Side
- Check `pipe_ready` is asserted
- Verify `rdi_valid` transitions
- Allow 3-4 cycles latency through CDC
- Monitor flow control signals

### Waveform Analysis
- Use `dump.vcd` with GTKWave for visual inspection
- Search for reset events
- Check clock frequency ratio (100 MHz : 150 MHz)
- Validate pointer Gray code transitions

## Simulation output example

After `make verilator` or `make regress`, you should see `[TEST]` lines, **`[SCOREBOARD] PASS`**, plus a **CDC Assertion Statistics** block from `cdc_mon.print_statistics()` (RDI/PIPE transfer counts per lane). Waveforms: `obj_dir/dump.vcd` (e.g. `make wave`).

## Continuous integration

GitHub Actions workflow `.github/workflows/verilator.yml` runs **`make regress`** (lint + Verilator smoke) on push/PR to `main` or `master`, then dependent jobs run **`make verilator_cov`** (optional **`coverage.info`** artifact) and **`make verilator_nl1`** (**NUM_LANES=1** smoke).

## Documentation Files

- **architecture.md** — In-depth design explanation with waveforms  
- **interface_spec.md** — Integration contract (parameters, reset, PIPE rules, CRC)  
- **verification_plan.md** — Regression commands, scoreboard, assertion policy  
- **uvm_verification.md** — UVM architecture, component tables, sequence matrix, and closure gaps  
- **CHANGELOG.md** — Semantic versioning history  

## License

MIT License - See LICENSE file

## Author & Contact

**Mark Thomas**  
Created: March 2026  
Repository: https://github.com/markrthomas/IP-ucie-rdi-to-pcie-pipe

---

**Note**: This RTL is suitable for FPGA/ASIC integration paths with your own timing and protocol validation. Run **`make regress`** (or `make lint` and `make verilator`) before tape-in; adapt files under `constraints/` for CDC timing in your flow.
