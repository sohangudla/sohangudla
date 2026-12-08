# Hi, I'm Sohan Gudla 👋

**Final-year B.Tech ECE student at Amrita Vishwa Vidyapeetham, Bengaluru (graduating 2027).**
I work on **RTL design, design verification and FPGA implementation**, and I like projects where I can measure the result on real hardware or prove it with a tool.

- 🎯 **Looking for:** entry-level / intern roles in RTL Design, Design Verification or FPGA (Bengaluru / Hyderabad)
- 🔧 **Working with:** Verilog, SystemVerilog, Xilinx Vivado, Artix-7 (Basys 3), Cadence Virtuoso & Modus, UPPAAL
- 📚 **Currently learning:** UVM and AMBA bus protocols (APB, AXI-Lite)

---

## ⭐ Featured projects

| Project | What I did | Key result |
|---|---|---|
| [**C4TERO PUF on FPGA**](https://github.com/sohangudla/c4tero-puf-fpga-basys3) | Co-designed: re-implemented a carry-chain TERO PUF on Basys 3 using Xilinx primitives, a mirrored manual floorplan and XADC-triggered recalibration | Branch delay mismatch cut from 417 ps to 29 ps (mean, post-route); 0 errors in 38,400 key bits on 3 boards after calibration |
| [**FPGA Smart Parking System**](https://github.com/sohangudla/fpga-smart-parking-system) | Wrote all the Verilog modules for a processorless controller: FSMs, sensor synchronizers and debounce, servo PWM, I2C LCD | Timing met at 100 MHz (WNS +4.720 ns), 728 LUTs, tested on a scaled physical model |
| [**Low-Power 4-bit ALU + Verification**](https://github.com/sohangudla/low-power-4bit-alu-functional-verification) | Designed the baseline and the final low-power version; layered class-based SystemVerilog testbench | Dynamic power 2.554 W → 1.307 W (−48.8%, Vivado estimate); 200 randomized transactions per design |
| [**AMBA AHB Formal Verification**](https://github.com/sohangudla/amba-ahb-systemc-tlm-model-checking) | Team project: model-checked a SystemC/TLM AHB design (1 master, 1 slave) in UPPAAL | Deadlock freedom over 1,241,387 states; tight timing bound N = 40 found by bisection; one-command reproducible |
| [**4-bit CSA: ATPG & Fault Simulation**](https://github.com/sohangudla/csa-4bit-dft-atpg-cadence-modus) | Stuck-at fault collapsing, ATPG and fault simulation in Cadence Modus, compared against Atalanta | 160 → 104 faults; 100% stuck-at coverage with 6 patterns |
| [**NoC Router, Traffic-Adaptive Arbitration**](https://github.com/sohangudla/noc-router-traffic-adaptive-arbitration) | Final-year project (co-designed): FPGA Network-on-Chip router in Verilog on Basys 3 | RTL, testbenches and Vivado reports in the repo |

### More projects
- **Circuit design:** [18T TSPC flip-flop](https://github.com/sohangudla/tspc-18t-flip-flop-low-power) in 45 nm (Cadence Virtuoso, ADE L, layout, PVT analysis)
- **Digital design:** [Multi-user ATM controller](https://github.com/sohangudla/multi-user-atm-controller-verilog) (15-state Moore FSM, 8 test cases, 36 self-checks)
- **Embedded:** [LPC2148 Bluetooth medicine-reminder clock](https://github.com/sohangudla/Bluetooth-Enabled-Digital-Clock-with-Alarm-and-Medicine-Reminder-using-LPC2148-Microcontroller) (bare-metal C) · [STM32 staircase lighting](https://github.com/sohangudla/stm32-smart-staircase-lighting)
- **ML / data:** [Smart antenna beamforming with ML](https://github.com/sohangudla/Optimizing-Smart-Antenna-Beamforming-Using-Supervised-Machine-Learning-Models) · [Supply-chain ETL](https://github.com/sohangudla/supply-chain-etl) · [Sensor data lake](https://github.com/sohangudla/sensor-data-lake) (both built with an AI coding assistant, disclosed in each repo's README)

---

## 🛠️ Tools & skills

- **HDL & verification:** Verilog · SystemVerilog (layered testbenches) · Formal model checking (UPPAAL)
- **FPGA:** Xilinx Vivado · Artix-7 / Basys 3 · XDC constraints, LOC/floorplanning, timing closure · XADC
- **ASIC / custom:** Cadence Virtuoso, ADE L, Layout XL (45 nm) · Cadence Modus (ATPG, fault simulation)
- **Embedded:** Embedded C (LPC2148, bare-metal) · STM32 · UART, I2C, SPI
- **General:** Linux · Bash · Git
