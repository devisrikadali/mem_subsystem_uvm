# 🧠 Memory Subsystem Design & Verification

[![QuestaSim](https://img.shields.io/badge/Simulator-QuestaSim-blue)](https://eda.sw.siemens.com/en-US/ic/questa/)
[![UVM](https://img.shields.io/badge/Methodology-UVM%201.2-green)](https://www.accellera.org/downloads/standards/uvm)
[![SystemVerilog](https://img.shields.io/badge/Language-SystemVerilog%202017-orange)](https://ieeexplore.ieee.org/document/8299595)
[![License](https://img.shields.io/badge/License-MIT-yellow)](LICENSE)

A complete, industrial-grade **memory subsystem** design and UVM-based verification environment targeting QuestaSim. The project implements a configurable **SRAM controller** with an **AXI4-Lite slave interface**, a **write buffer**, a **read prefetch unit**, and a **parity/ECC protection layer** — all verified with a layered UVM testbench including functional coverage and constrained-random stimulus.

---

## 📐 Architecture Overview

```
                     ┌─────────────────────────────────────────┐
                     │           Memory Subsystem               │
                     │                                          │
 AXI4-Lite Master ──►│  AXI Slave │ Write Buffer │ Rd Prefetch │──► SRAM Array
                     │            │              │             │
                     │       ECC / Parity Protection Layer     │
                     └─────────────────────────────────────────┘
```

### RTL Modules
| Module | Description |
|---|---|
| `mem_subsystem_top.sv` | Top-level integration |
| `axi4_lite_slave.sv`   | AXI4-Lite protocol interface |
| `sram_ctrl.sv`         | SRAM timing controller (configurable latency) |
| `sram_model.v`         | Behavioral SRAM model (Verilog) |
| `write_buffer.sv`      | 8-entry write coalescing buffer |
| `read_prefetch.sv`     | Sequential prefetch unit |
| `ecc_enc.sv`           | SECDED ECC encoder |
| `ecc_dec.sv`           | SECDED ECC decoder / error injection |
| `parity_check.sv`      | Byte-parity checker |

### UVM Testbench
| Component | Description |
|---|---|
| `mem_tb_top.sv` | Testbench top, clocking, reset |
| `mem_env.sv` | UVM Environment |
| `axi_agent/` | Active AXI4-Lite UVM Agent (driver, monitor, sequencer) |
| `mem_agent/` | Passive memory bus monitor agent |
| `mem_scoreboard.sv` | Reference model + scoreboard |
| `mem_coverage.sv` | Functional coverage collector |
| `mem_seq_lib.sv` | Sequence library |
| `tests/` | UVM test classes |

---

## 🗂️ Directory Structure

```
mem_subsystem_uvm/
├── rtl/                        # Design under test (RTL)
│   ├── mem_subsystem_top.sv
│   ├── axi4_lite_slave.sv
│   ├── sram_ctrl.sv
│   ├── sram_model.v
│   ├── write_buffer.sv
│   ├── read_prefetch.sv
│   ├── ecc_enc.sv
│   ├── ecc_dec.sv
│   └── parity_check.sv
│
├── tb/                         # UVM Testbench
│   ├── mem_tb_top.sv           # Testbench top
│   ├── env/
│   │   ├── mem_env.sv
│   │   ├── mem_scoreboard.sv
│   │   └── mem_coverage.sv
│   ├── agents/
│   │   ├── axi_agent/
│   │   │   ├── axi_agent.sv
│   │   │   ├── axi_driver.sv
│   │   │   ├── axi_monitor.sv
│   │   │   ├── axi_sequencer.sv
│   │   │   └── axi_seq_item.sv
│   │   └── mem_agent/
│   │       ├── mem_agent.sv
│   │       └── mem_monitor.sv
│   ├── sequences/
│   │   └── mem_seq_lib.sv
│   └── tests/
│       ├── mem_base_test.sv
│       ├── mem_smoke_test.sv
│       ├── mem_random_test.sv
│       ├── mem_ecc_test.sv
│       └── mem_stress_test.sv
│
├── scripts/                    # Simulation scripts
│   ├── Makefile
│   ├── questa_compile.do
│   ├── questa_sim.do
│   └── questa_cov.do
│
├── docs/                       # Documentation
│   ├── spec/
│   │   └── mem_subsystem_spec.md
│   └── coverage_plan.md
│
└── sim/                        # Simulation outputs (git-ignored)
    ├── questa/
    ├── logs/
    └── waves/
```

---

## 🚀 Quick Start

### Prerequisites
- **QuestaSim** ≥ 2021.1 (or ModelSim PE)
- **UVM 1.2** (bundled with QuestaSim)
- GNU Make ≥ 4.0

### Run a test
```bash
# Clone the repo
git clone https://github.com/<your-user>/mem_subsystem_uvm.git
cd mem_subsystem_uvm

# Compile and run smoke test
make smoke

# Run full random regression
make regression

# Run with waveform dump
make TEST=mem_random_test waves

# Open coverage report
make coverage
```

### Make Targets
| Target | Description |
|---|---|
| `make compile` | Compile RTL + TB |
| `make smoke` | Run `mem_smoke_test` |
| `make random` | Run `mem_random_test` |
| `make ecc` | Run `mem_ecc_test` (ECC injection) |
| `make stress` | Run `mem_stress_test` |
| `make regression` | Run all tests, collect coverage |
| `make coverage` | Open QuestaSim coverage GUI |
| `make waves` | Run with wave dump + open viewer |
| `make clean` | Remove sim artifacts |

---

## 🧪 Test Suite

| Test | Stimulus | Checks |
|---|---|---|
| `mem_smoke_test` | Single write → read | Data integrity |
| `mem_random_test` | Constrained-random R/W | Scoreboard, X/Z checks |
| `mem_ecc_test` | Single / double-bit error injection | Correction & detection flags |
| `mem_stress_test` | Back-to-back transfers, boundary addresses | No deadlock, timing |

---

## 📊 Coverage Goals

| Category | Target |
|---|---|
| Code coverage (line/branch/toggle) | ≥ 95% |
| Functional – address zones | 100% |
| Functional – burst types | 100% |
| Functional – ECC scenarios | 100% |
| Functional – write-buffer full/empty | 100% |

---

## 📄 License
MIT © 2024 — see [LICENSE](LICENSE).
