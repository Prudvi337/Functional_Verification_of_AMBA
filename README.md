# Functional Verification of AMBA Bridge (AHB ↔ APB)

A university/academic project that implements and verifies an AMBA bridge between an AHB master and APB slaves using multiple verification approaches: SystemVerilog OOP testbench and a UVM-based VIP environment.

## Project Overview

This repository collects work across four checkpoints demonstrating increasing verification sophistication:

- Checkpoint 1 — Initial Project Proposal: project goals and planned methodology.
- Checkpoint 2 — Verification Plan: verification strategy, metrics, and milestones.
- Checkpoint 3 — SystemVerilog OOP Testbench: two VIP implementations ("First VIP" and "VIP_Different_Approach") with standalone SV testbenches, monitors, drivers, scoreboard, coverage, and generator/transaction components.
- Checkpoint 4 — UVM Based Testbench: a full UVM VIP (`AHB_APB_UVM_VIP`) with AHB and APB agents, sequences, env, scoreboard and a `tb_top.sv` UVM top.

The DUT (bridge) connects an AHB master interface to APB slaves. The verification environments exercise single and burst AHB transactions that map to APB transfers through the bridge.

## Repository Structure (selected)

- `Checkpoint 3_ SystemVerilog OOP Testbench/First VIP/` — an OOP-style SV VIP with `top.sv`, `driver.sv`, `monitor.sv`, `environment.sv`, `scoreboard.sv`, `coverage.sv`, and related files.
- `Checkpoint 3_ SystemVerilog OOP Testbench/VIP_Different_Approach/` — alternate OOP VIP and `final_report.txt` (coverage results included).
- `Checkpoint 4_UVM_Based Testbench/AHB_APB_UVM_VIP/` — UVM-based VIP with `tb_top.sv`, `DUT.sv`, agent components (`ahb_agent.sv`, `apb_agent.sv`), sequences, and tests.

## Highlights & Findings

- The `VIP_Different_Approach/final_report.txt` contains coverage dumps and shows partial coverage for transaction-level covergroups. Coverage indicates areas still needing work (burst types, some size and transaction-type combinations are unhit).
- `Checkpoint 4` includes a UVM environment (`tb_top.sv`) ready to run tests such as `ahb_apb_burst_write_test` (selected by default in `tb_top.sv`).

## How to run (examples)

Notes: the project uses plain SystemVerilog files and simple Makefiles / run scripts. You can run simulations with any SystemVerilog simulator (Questa/ModelSim, VCS, Xcelium). Examples below assume usage of Questa/ModelSim (adapt the commands for your simulator).

1) Run the OOP/SystemVerilog testbenches (Checkpoint 3):
   - Open the `Checkpoint 3_ SystemVerilog OOP Testbench/First VIP/` folder and inspect `Makefile` and `run.do` for simulator-specific commands.
   - Typical flow with Questa (from that folder):

   ```powershell
   vsim -c -do run.do
   ```

2) Run the UVM-based testbench (Checkpoint 4):
   - Go to `Checkpoint 4_UVM_Based Testbench/AHB_APB_UVM_VIP/`.
   - `tb_top.sv` is the UVM top; it includes and configures interfaces and selects the test in the initial block.
   - Example Questa flow (from the `AHB_APB_UVM_VIP` directory):

   ```powershell
   vlib work; vlog -sv *.sv; vsim -c tb_top -do "run -all; quit"
   ```

   - Alternatively the `Makefile` in that folder may expose `sim`/`run` targets — inspect it and use `make sim` if available.

3) Collecting coverage and reports
   - The OOP testbench includes coverage (seen in `coverage.sv`) and the `VIP_Different_Approach/final_report.txt` includes a coverage dump.
   - For UVM/Questa, enable coverage collection with simulator flags (e.g., `-coverage std` or vendor-specific flags) and use the simulator's coverage tools to generate reports.

## Key Files to Inspect

- `Checkpoint 3_ SystemVerilog OOP Testbench/First VIP/top.sv` — top-level for OOP approach
- `Checkpoint 3_ SystemVerilog OOP Testbench/VIP_Different_Approach/final_report.txt` — coverage dump and metrics
- `Checkpoint 4_UVM_Based Testbench/AHB_APB_UVM_VIP/tb_top.sv` — UVM top; run tests from here
- `Checkpoint 4_UVM_Based Testbench/AHB_APB_UVM_VIP/DUT.sv` — bridge implementation used in UVM
- `Checkpoint 4_UVM_Based Testbench/AHB_APB_UVM_VIP/Makefile` — build/run helper

## Development Notes & Suggestions

- Coverage gaps shown in `final_report.txt` indicate missing scenarios: implement sequences to generate burst/incr/wrap transactions, size=word transactions, and more concurrent agent activity.
- Add directed tests for edge cases: bus busy cycles, back-to-back bursts, and error responses.
- Consider enabling constrained-random tests and functional cross-coverage between AHB control signals and APB responses.

## How you can contribute / next steps

- Add README-based run instructions inside each checkpoint folder pointing to exact Makefile targets.
- Create small scripts to automate compilation and simulation across simulators (Questa/VCS/Xcelium).
- Improve coverage by adding tests for missing bins (burst types, sizes, Htrans seq/busy).
