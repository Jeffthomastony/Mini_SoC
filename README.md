# Mini SoC

A small System-on-Chip built in Verilog for learning digital design and RTL-to-simulation flow. It integrates a counter, a 2-bit ALU, and a 2:1 multiplexer as reusable IP blocks connected on a single top-level module, simulated with Verilator and viewed in GTKWave.

## Architecture

```
                         ┌─────────────────────┐
                         │      mini_soc        │
                         │                       │
clk ────────────────────▶│                       │
rst ────────────────────▶│   ┌───────────┐       │
                         │   │  counter   │       │
                         │   │  (4-bit)   │──┐    │
                         │   └───────────┘  │    │
                         │            count[3:0]  │
                         │                  │     │
                         │        ┌─────────┴───┐ │
                         │  count[3:2] (in0)     │ │
                         │        │              │ │
                         │        │   ┌────────┐ │ │
                         │        │   │  alu   │ │ │
                         │  count[1:0]│ (2-bit)│ │ │
                         │   a,b ────▶│ add/sub│ │ │
alu_sel ─────────────────▶│           └───┬────┘ │ │
                         │           alu_out(in1)│ │
                         │               │       │ │
                         │           ┌───▼────┐  │ │
mux_sel ─────────────────▶│           │  mux   │◀─┘ │
                         │           │ (2:1)  │    │
                         │           └───┬────┘    │
                         │               │         │
                         └───────────────┼─────────┘
                                          ▼
                                      soc_out[1:0]
```

- **counter** — free-running 4-bit up-counter, synchronous reset.
- **alu** — 2-bit ALU that adds or subtracts its two inputs, selected by `sel`.
- **mux** — 2-bit 2:1 mux that picks between the raw counter output and the ALU result.
- **mini_soc** — top-level module that wires the three blocks together: the counter's upper 2 bits (`count[3:2]`) feed one ALU operand and the mux's `in0`; the lower 2 bits (`count[1:0]`) feed the other ALU operand; the ALU result feeds the mux's `in1`; the mux output is the SoC's single output, `soc_out`.

## Modules

| File | Module | Description |
|---|---|---|
| `counter.v` | `counter` | 4-bit synchronous up-counter with synchronous reset. Increments every clock edge; resets to `0` when `rst` is high. |
| `alu.v` | `alu` | 2-bit ALU. `sel = 0` → `result = a + b` (add); `sel = 1` → `result = a - b` (subtract). |
| `mux.v` | `mux` | 2-bit 2:1 multiplexer. `sel = 0` → `out = in0`; `sel = 1` → `out = in1`. |
| `mini_soc.v` | `mini_soc` | Top-level module integrating the counter, ALU, and mux into one SoC. |
| `mini_soc_tb.v` | `mini_soc_tb` | Testbench: generates the clock, releases reset, and toggles `alu_sel` / `mux_sel` at different times to exercise the design. Dumps waveforms to `dump.vcd`. |
| `run.sh` | — | Build-and-simulate script (Verilator → GTKWave). |

## Top-level ports (`mini_soc`)

| Port | Direction | Width | Description |
|---|---|---|---|
| `clk` | input | 1 | System clock |
| `rst` | input | 1 | Synchronous reset (active high) |
| `alu_sel` | input | 1 | Selects ALU operation: `0` = add, `1` = subtract |
| `mux_sel` | input | 1 | Selects mux output: `0` = counter bits, `1` = ALU result |
| `soc_out` | output | 2 | Final SoC output |

## Prerequisites

- [Verilator](https://www.veripool.org/verilator/) (simulation/compilation)
- [GTKWave](https://gtkwave.sourceforge.net/) (waveform viewing)
- A C++ compiler supporting C++20 (used by the Verilator build)

## Running the simulation

```bash
chmod +x run.sh
./run.sh
```

This will:
1. Compile `counter.v`, `alu.v`, `mux.v`, `mini_soc.v`, and `mini_soc_tb.v` with Verilator (`--top mini_soc_tb`, tracing enabled).
2. Build the simulation binary via the generated `obj_dir/Vmini_soc_tb.mk`.
3. Run the simulation binary, producing `dump.vcd`.
4. Launch GTKWave to display the waveform.

### Testbench sequence

- `t=0`: `rst = 1`
- `t=10`: `rst = 0` (design starts counting)
- `t=30`: `alu_sel = 1` (switch to subtraction)
- `t=60`: `mux_sel = 1` (route ALU result to output)
- `t=100`: `alu_sel = 0` (switch back to addition)
- `t=120`: `mux_sel = 0` (route counter bits to output)
- `t=170`: simulation ends

Waveform signals of interest: `count[3:0]`, `alu_out[1:0]`, `alu_sel`, `mux_sel`, `soc_out[1:0]`.

## Project status

Simulated and verified in GTKWave — counter increments correctly, the ALU switches between add/subtract as `alu_sel` toggles, and the mux correctly routes between the raw counter bits and the ALU result as `mux_sel` toggles.

## Author

Jeff Thomas Tony — ECE student, St. Joseph's College of Engineering and Technology, Kottayam
