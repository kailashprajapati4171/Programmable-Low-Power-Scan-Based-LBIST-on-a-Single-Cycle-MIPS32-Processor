# Programmable Low-Power Scan-Based LBIST on a Single-Cycle MIPS32 Processor
**Course:** VL405 Design for Testability Lab  
**Group 3:** Kovid Agarwal (B24488), Anubhav Kumar Das (B24477), Kailash (B24486)

## Submission Package Contents

### 1. `rtl/` — Complete Synthesizable VHDL Hardware
- `rtl/dft/`:
  - `toggle_rate_controller.vhd`: The core low-power module implementing programmable transition throttling and hold-on-suppress bit recirculation.
  - `lfsr64.vhd`: 64-bit LFSR PRPG with primitive polynomial x^64 + x^63 + x^61 + x^60 + 1.
  - `phase_shifter.vhd`: 144-output XOR expansion network (channel separation > 2^47 cycles).
  - `misr32.vhd`: 32-bit Multiple-Input Signature Register response compactor (16 inputs).
  - `lbist_ctrl.vhd`: Central test FSM controller (sequencing shift, capture, and post-test return).
  - `mips_core.vhd`: Scanned core test view (diagonal chain stitching, 10-AND select blocking, 10-site fault injector).
  - `mips_lbist_top.vhd`: Top-level integration connecting core, memories, and BIST engine.
  - `scan_ff.vhd` & `scan_reg.vhd`: Multiplexed-D scan flip-flop primitives.
  - `mips_dft_pkg.vhd`: Scan architecture parameters, chain lengths, and record types.
- `rtl/core/`:
  - Repaired single-cycle MIPS32 processor modules: `alu.vhd`, `alu_control.vhd`, `control_unit.vhd`, `register_file.vhd`, `program_counter.vhd`, `pc_adder.vhd`, `fullAdder_32bit.vhd`, `mux_32x_2to1.vhd`, `mux_5x_2to1.vhd`, `and2_gate.vhd`, `shifter_2left.vhd`, `sign_extend_16to32.vhd`, `instructions_memory.vhd`, `data_memory.vhd`, `mips.vhd`.

### 2. `tb/` — VHDL Simulation Testbenches
- `tb_lbist.vhd`: Master self-checking testbench automating all 20 Vivado runs (Runs 0–19).
- `toggle_monitor.vhd`: Real-time activity monitor tracking shift toggles, peak toggles, and scan-in transitions.
- `tb_scan.vhd`: Isolated scan chain flush integrity (73/72 clocks) and functional capture testbench.
- `tb_mips_func.vhd`: Processor functional mission-mode verification testbench (40 cycles, 4 stores).
- `lbist_golden_pkg.vhd`: Bit-accurate golden signatures, cycle counts, and activity targets.
- `tb_util_pkg.vhd`: String formatting and hex conversion simulation utilities.

### 3. `scripts/` — Golden Reference Model & Analysis Tools
- `lbist_model.py`: Bit-accurate Python script predicting signatures and toggle counts.
- `lbist_lib.py`: Core reference library implementing netlist graph parsing, zero-delay WSA modeling, and bit-parallel fault simulation.
- `mips_iss.py`: Independent single-cycle MIPS32 architectural instruction set simulator.
- `analyze.py`: Multi-seed power, WSA, and fault coverage statistical analyzer.
- `plot.py`: Figure plotting generator.
- `gen_phase_shifter.py` & `phase_shifter_taps.json`: Phase shifter XOR tap synthesis.
- `netlist/core_netlist.json`: Synthesized gate netlist used for reference modeling.

### 4. `waveform_results_and_visuals/` — Plotted Waveforms and Graphical Results
- `fig_activity_trace.png`: Per-cycle switching activity trace showing elimination of power spikes.
- `fig_toggle_rate.png`: Linearity verification across 40 programmed alpha settings.
- `fig_power_reduction.png`: Flip-flop and combinational logic power reduction curves.
- `fig_fc_curves.png`: Stuck-at fault coverage progression up to 16,384 patterns.
- `fig_fc_delta.png`: Fault coverage delta comparing diagonal vs naive chain mapping.
- `fig_cell_profile.png`: Per-cell toggle distribution across all 1,154 scan flip-flops.
- `fig_mips_arch.png`: Single-cycle MIPS32 datapath and scan partition diagram.

### 5. `report/` — Complete Project Documentation
- `main.tex`: Publication-grade IEEE formatted report with full technical appendices.
- `report.docx`: Comprehensive Word document report.
