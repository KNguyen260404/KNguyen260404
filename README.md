<p align="center">
  <img src="assets/banner_chip.png" alt="Khoi Nguyen: Physical Design, Synthesis, Digital IC Design" width="100%">
</p>

<img src="assets/mascot.svg" align="right" width="200" alt="Chip mascot">

### 👋 Hi there, I'm Khoi Nguyen

I turn RTL into layouts, then try hard to prove they are right. My focus is **Synthesis** and **Physical Design**: floorplan, power plan, placement, CTS, routing, STA, and physical verification. I also design digital IPs, and RF and analog blocks.

<p>
  <img src="https://img.shields.io/badge/PDK-SkyWater%20130nm-06b6d4?style=for-the-badge&labelColor=1b0b3b" alt="SkyWater 130nm">
  <img src="https://img.shields.io/badge/Flow-RTL%20to%20GDSII-7c3aed?style=for-the-badge&labelColor=1b0b3b" alt="RTL to GDSII">
  <img src="https://img.shields.io/badge/Sky130%20layouts-5%20SoCs%20%2B%203%20crypto%20IPs-c026d3?style=for-the-badge&labelColor=1b0b3b" alt="5 SoCs and 3 crypto IPs">
  <img src="https://img.shields.io/badge/Physical%20Design%20notes-690%20Q%26A-db2777?style=for-the-badge&labelColor=1b0b3b" alt="690 Physical Design Q and A">
</p>

### 📚 Currently exploring

CMOS circuits, digital systems, computer architecture, and the ASIC / FPGA flow.

<br clear="right">

## 🏆 Awards and academics

| Achievement | Project |
|---|---|
| 🥉 **Third Prize**, university-level Student Scientific Research | [**DES_IP**](https://github.com/KNguyen260404/DES_IP): DES encryption IP core |
| 🥉 **Third Prize**, university-level Student Scientific Research | *Research and Design of RF ICs for Wireless Applications Using Open Source Software Tools* |
| 🌟 **Promising Project**, 2nd Smart City IC Design Contest | **CAN Bus Attack Detection Chip on Cars**, continued as [**CANBUS_IDS_SoC**](https://github.com/KNguyen260404/CANBUS_IDS_SoC) |
| 🎓 **Graduation thesis, 9.2 / 10** | [**ASCON_IP**](https://github.com/KNguyen260404/ASCON_IP): *Research and Design of a High-Performance ASCON Encryption Core Using ASIC Technology*<br>(Nghiên cứu và thiết kế lõi mã hóa ASCON hiệu năng cao sử dụng công nghệ ASIC) |

## 🚀 Flagship: Raven, a RISC-V mixed-signal SoC on Sky130

The efabless Raven SoC, rebuilt on an open 130 nm process with open-source tools, from RTL to a full-chip GDS with pad ring. Every analog block was designed from the transistor up.

<p align="center">
  <a href="https://github.com/KNguyen260404/RAVEN_MIXED_SIGNAL_SoC"><img src="assets/raven_chip.png" alt="Full-chip layout of Raven on Sky130 with 51 pads" width="85%"></a>
</p>

| | |
|---|---|
| **What is inside** | PicoRV32 CPU, 1 KB SRAM, two 8-bit SAR ADCs, 8-bit DAC, 50 MHz PLL, LDO, bandgap, 3 clock sources, 51 pads |
| **Die** | 1940 × 1341 µm (2.60 mm²) |
| **Timing** | 50 MHz, setup and hold met at all 9 corners |
| **Verification** | Chip-level LVS clean; 0 antenna, 0 detail-route DRC; RTL-to-netlist LEC equivalent; gate-level simulation passed |
| **Still open** | Foundry signoff DRC and waivers. Not taped out |

📄 [Full report (in Vietnamese)](https://github.com/KNguyen260404/RAVEN_MIXED_SIGNAL_SoC/blob/main/README.md)

## 🚗 CANBUS_IDS_SoC: a RISC-V SoC that detects attacks on the CAN bus

It listens to a car's CAN bus, scores every frame with a hardware **Random Forest**, and raises an alarm when a CAN ID starts misbehaving. RTL to GDS on Sky130 with open-source tools.

<p align="center">
  <a href="https://github.com/KNguyen260404/CANBUS_IDS_SoC"><img src="assets/canbus_ids_soc.png" alt="Full-chip layout of CANBUS_IDS_SoC on Sky130 with 29 pads and five SRAM macros" width="85%"></a>
</p>

| | |
|---|---|
| **What is inside** | PicoRV32 CPU, listen-only CAN receiver, 21-tree Random Forest engine, alert aggregator, 5 SRAM macros (8 KB), SPI flash, UART, GPIO |
| **Full chip** | 2620 × 1650 µm (4.32 mm²), 29 pads, power-on reset, fill, and seal ring |
| **SoC core** | 1875 × 1077 µm (2.02 mm²), about 26,800 logic cells |
| **Timing** | 50 MHz, setup / hold WNS **+0.258 / +0.055 ns** over 9 corners, measured through the pads |
| **Clock tree** | Built by hand across five macros: 228 buffers, 3.58 ns worst latency at SS, where four flash-input flip-flops are delayed on purpose (useful skew) |
| **Power** | 20.4 mW at TT, from gate-level activity |
| **Verification** | Chip-level LVS clean; 0 antenna; 0 DRC outside the PDK SRAM and pad cells; LEC equivalent; through the pads, the post-route netlist boots from flash and flags a real attack exactly like the RTL |
| **Detection** | Early warning catches 311 of 318 attack bursts in the test set (Python model, matched by the RTL) |
| **Still open** | Clock latency and skew at SS exceed my own targets (2.5 and 0.40 ns), although timing is met. Foundry signoff DRC, SDF simulation, and dynamic IR drop are not done. Not taped out |

📄 [Full report (in Vietnamese)](https://github.com/KNguyen260404/CANBUS_IDS_SoC/blob/main/README_CANBUS_IDS_SOC_FULL_CHIP.md)

## 🔗 ASCON_DMA_SoC: a RISC-V SoC with DMA-fed authenticated encryption

The CPU writes one descriptor address; the hardware reads SRAM, runs **Ascon-AEAD128** (NIST SP 800-232), stores the result and tag, then raises an interrupt. RTL to GDS on Sky130 with open-source tools.

<p align="center">
  <a href="https://github.com/KNguyen260404/ASCON_DMA_SoC"><img src="assets/ascon_dma_soc.png" alt="Full-chip layout of ASCON_DMA_SoC on Sky130 with 28 pads and four SRAM macros" width="85%"></a>
</p>

| | |
|---|---|
| **What is inside** | PicoRV32 CPU, descriptor-based DMA, Ascon-AEAD128 engine, 8 KB SRAM on a 128-bit bus (4 macros), SPI flash, UART, GPIO |
| **Full chip** | 2516 × 2040 µm (5.13 mm²), 28 pads, metal fill |
| **SoC core** | 1769 × 1463 µm (2.59 mm²), about 48,200 logic cells |
| **Speed** | 1,024 bytes encrypted in 430 clocks, against 474,216 clocks for C code on the same CPU |
| **Timing** | 50 MHz, setup / hold WNS **+0.061 / +0.066 ns** over 9 corners, measured through the pads; about +0.004 / +0.070 ns once metal fill is counted (estimate) |
| **Power** | 27.9 mW at TT with the DMA running, from gate-level activity |
| **Verification** | Chip-level LVS clean; 0 antenna; 0 DRC outside the PDK SRAM and pad cells; LEC equivalent; the post-route netlist boots from flash through the pads and matches the RTL |
| **Still open** | Setup margin is thin. SRAM timing at SS and FF is scaled from the TT library. No SDF simulation or dynamic IR drop. Not taped out |

📄 [Full report (in Vietnamese)](https://github.com/KNguyen260404/ASCON_DMA_SoC/blob/main/README.md)

## 😴 DROWSINESS_MIXED_SIGNAL_SoC: driver drowsiness detection, full chip on Sky130

A RISC-V SoC with a CNN accelerator that classifies each eye image as open or closed, and firmware that turns the results into a drowsiness level and an alarm. The analog side measures ambient light and adjusts the infrared LED.

<p align="center">
  <a href="https://github.com/KNguyen260404/DROWSINESS_MIXED_SIGNAL_SoC"><img src="assets/drowsiness_soc.png" alt="Full-chip layout of DROWSINESS_MIXED_SIGNAL_SoC on Sky130 with 54 pads, six SRAM macros, a CNN macro, and an analog strip" width="85%"></a>
</p>

| | |
|---|---|
| **What is inside** | PicoRV32, INT8 CNN accelerator as a hard macro, 12 KB SRAM, SPI flash and image input, photodiode TIA, 8-bit ADC and DAC, bandgap, LDO, PLL, crystal and RC oscillators |
| **Full chip** | 2030 × 2951 µm (5.99 mm²), 54 pads, fill, and seal ring |
| **CNN** | 5,448 weights, 97.99% of images correct on 6 people never used for training, 4.07 ms per image at 50 MHz |
| **Timing** | 50 MHz, setup / hold WNS **+0.456 / +0.153 ns** over 9 corners, measured through the pads |
| **Verification** | Chip-level LVS clean; 0 antenna; 0 DRC outside the PDK SRAM and pad cells; LEC equivalent; the post-route netlist boots from flash through the pads and matches the RTL |
| **Still open** | Fill load is measured on the critical nets only (+0.371 ns setup at the slow corner), not extracted for the whole chip. Analog noise is checked at five corners (0.29 LSB rms worst) but mismatch only at TT, and neither includes the ADC. SRAM input slews exceed the library table at SS. Dynamic IR drop (116 to 183 mV) is an estimate with assumed bond wires. ChipFoundry's checker does not accept the OpenRAM SRAM macros, so they must be replaced before tape-out. Not taped out |

📄 [Full report (in Vietnamese)](https://github.com/KNguyen260404/DROWSINESS_MIXED_SIGNAL_SoC/blob/main/README.md)

## 🧠 CPU_RISC_V: a 5-stage RV32I processor, full chip on Sky130

A classic IF, ID, EX, MEM, WB pipeline with forwarding, load-use stall, and flush, taken from RTL to a full-chip GDS with pad ring. Two on-chip SRAMs are loaded and read back over SPI.

<p align="center">
  <a href="https://github.com/KNguyen260404/CPU_RISC_V"><img src="assets/cpu_risc_v_chip.png" alt="Full-chip layout of CPU_RISC_V on Sky130 with 17 pads and two SRAM macros" width="70%"></a>
</p>

| | |
|---|---|
| **What is inside** | 5-stage RV32I pipeline, 2 KB instruction SRAM, 2 KB data SRAM, SPI debug bridge, power-on reset |
| **Full chip** | 1695 × 1600 µm (2.71 mm²), 17 pads, fill, and seal ring |
| **Timing** | 50 MHz, setup / hold WNS **+1.393 / +0.153 ns** over 9 corners |
| **Power** | 11.0 mW at TT, from gate-level activity |
| **RTL checks** | 1,000 random programs against a reference model, 37 of 37 RV32UI tests, 20 of 20 injected bugs caught |
| **Verification** | Chip-level LVS clean; 0 antenna; 0 DRC outside the PDK SRAM and pad cells; LEC equivalent; gate-level simulation through the pads passed |
| **Still open** | No interrupts, CSRs, or multiply. Foundry signoff DRC. Not taped out |

📄 [Full report (in Vietnamese)](https://github.com/KNguyen260404/CPU_RISC_V/blob/main/README_CPU_RISC_V_FULL_CHIP.md)

## 🔐 Crypto IP cores: RTL to GDSII on Sky130

Three IPs, one gated flow. Each IP ships RTL, testbench, SDC, GDS, LEF, LIB, SPEF, and a full report covering the algorithm, the architecture, and signoff.

| IP | Function | Clock | Encrypt throughput | Die | Setup / hold WNS, 9 corners |
|---|---|---:|---:|---:|---:|
| [**ASCON_IP**](https://github.com/KNguyen260404/ASCON_IP) 🎓 | Ascon-128 AEAD, Hash, XOF | 150 MHz | 1,373 Mbps | 370 × 370 µm | +0.213 / +0.065 ns |
| [**DES_IP**](https://github.com/KNguyen260404/DES_IP) 🥉 | DES encrypt / decrypt | 150 MHz | 534 Mbps | 210 × 210 µm | +0.431 / +0.176 ns |
| [**AES_IP**](https://github.com/KNguyen260404/AES_IP) | AES-128 encrypt / decrypt | 62.5 MHz | 667 Mbps | 530 × 530 µm | +0.004 / +0.139 ns |

All three IPs are complete: **0** DRC, LVS, and antenna errors, **LEC equivalent**, and **0** mismatches in post-route gate-level simulation.

📄 Full reports (in Vietnamese): [ASCON](https://github.com/KNguyen260404/ASCON_IP/blob/main/README_ASCON_FULL_IP_CORE.md) · [DES](https://github.com/KNguyen260404/DES_IP/blob/main/README_DES_FULL_IP_CORE.md) · [AES](https://github.com/KNguyen260404/AES_IP/blob/main/README_AES_FULL_IP_CORE.md)

## 🌐 CHIPYARD_BIGSOC: a 13-core RISC-V SoC with a network-on-chip, through the full Chipyard flow

**Status: planning. No layout yet.** The goal is to rebuild every block of this reference SoC and take it through the complete **Chipyard** flow on Sky130: **Chisel → Verilator → Hammer → Yosys → OpenROAD → GDS**. The floorplan will be my own.

<p align="center">
  <img src="assets/chipyard_bigsoc_reference.png" alt="Reference block diagram: 2 big, 3 medium and 8 small cores, 4 L2 banks, accelerators and I/O joined by a network-on-chip" width="70%">
</p>
<p align="center"><i>Reference diagram from the <a href="https://constellation.readthedocs.io/en/latest/index.html">Constellation</a> documentation (UC Berkeley), not my layout.</i></p>

| | |
|---|---|
| **Planned blocks** | 2 big, 3 medium, and 8 small Rocket cores, 4 L2 banks, ML, DSP, and crypto accelerators, NIC, JTAG debug |
| **Planned interconnect** | Constellation network-on-chip, 42 routers |
| **Flow** | Chipyard with Hammer: Yosys, OpenROAD, KLayout, Magic, Netgen |
| **Full chip** | N/A |
| **Timing** | N/A |
| **Power** | N/A |
| **Verification** | N/A |

📄 [My guide to Chipyard (in Vietnamese)](https://github.com/KNguyen260404/CHIPYARD_GUIDE)

## 🧩 More projects

- **High-Performance Cryptography on GPU**: *Implementation of High-Performance ASCON Security Algorithm for Facial Security Video Streaming System on Tensor Core-Integrated GPU.* Lightweight cryptography, CUDA and Tensor Core optimization, secure video streaming.
- **CAN Bus Security Chip for Smart Cities**: *Design of CAN Bus Attack Detection Chip on Cars.* Hardware-level CAN bus intrusion detection for automotive security. Continued as [CANBUS_IDS_SoC](https://github.com/KNguyen260404/CANBUS_IDS_SoC), above.
- **Open-Source RF IC Design** 🥉: *Research and Design of RF ICs for Wireless Applications Using Open Source Software Tools.*
- **RF and analog circuit library**: 30 RF topics at transistor level, including LNAs, mixers, VCOs, PAs, and PLLs.
- **Physical Design knowledge base**: 690 questions and answers across 19 areas, from floorplan to ECO, plus lessons learned from real bugs.
- **[Smart_parking_system_verilog](https://github.com/KNguyen260404/Smart_parking_system_verilog)**: digital parking controller in Verilog.

## ⚙️ My flows: from RTL to GDS

### OpenLane_Custom_FLow: OpenLane with the working style of a commercial flow

My own layer on top of **LibreLane**, used on Sky130. It splits the run into the stages a PnR engineer expects, checks each one before the next starts, and creates separate signoff folders from the PnR result.

<p align="center">
  <a href="https://github.com/KNguyen260404/OpenLane_Custom_FLow"><img src="assets/flow_reports_timing.gif" alt="Animated timing paths running over the routed DES core, failing paths in pink, then the squares that most failing paths cross" width="85%"></a>
</p>
<p align="center"><i>203 real setup paths of my DES core, drawn along the routed wires by arrival time. All of them meet timing at 10 ns; the animation estimates what would fail at 7 ns.</i></p>

| | |
|---|---|
| **PnR stages** | synthesis, init, floorplan, place_opt, cts, cts_opto, route_auto, route_opt, chip_finish, fill_drc, write_data |
| **Signoff** | `vcreate_rcx`, `vcreate_sta`, `vcreate_pv`, `vcreate_fv`: extraction, STA at 9 corners, DRC / LVS / antenna, and LEC |
| **Faster signoff** | Independent checks run in parallel: ASCON 239 → **121 s**, CNN with 5 SRAMs 939 → **480 s**, with identical results |
| **Hierarchical design** | TOP and SUB exchange budgets, LEF, LIB, and SPEF; the TOP is signed off with flat STA |
| **Tried on** | DES from RTL to signoff, an 8-bit PWM, and a TOP with two instances of a hardened SUB |
| **Still open** | The `.csh` wrappers have run for real only up to `init`, and the OpenROAD GUI command `reports_timing` only against a mock. The path animation above uses real reports |

📄 [Beginner guide, from installation to signoff (in Vietnamese)](https://github.com/KNguyen260404/OpenLane_Custom_FLow#readme) · [Test results](https://github.com/KNguyen260404/OpenLane_Custom_FLow/blob/main/Testing_New_Flow.md)

### CHIPYARD_GUIDE: the Chipyard flow, explained in Vietnamese

**Chisel → Verilog → Verilator → Hammer → Yosys / OpenROAD → GDS.** A study guide to UC Berkeley's Chipyard, written from its documentation: Rocket Chip, Configs, TileLink, adding your own IP, simulation, and the Hammer VLSI flow. I have not run the flow yet; CHIPYARD_BIGSOC, above, will be my first design with it.

📄 [Read the guide (in Vietnamese)](https://github.com/KNguyen260404/CHIPYARD_GUIDE#readme)

## 🛠️ Toolbox

| Area | Tools |
|---|---|
| **RTL to GDSII** | Cadence Innovus, Synopsys Fusion Compiler, OpenLane, LibreLane, OpenROAD, Yosys |
| **Timing and verification** | OpenSTA, Magic, KLayout, Netgen, ABC (LEC) |
| **Simulation** | Icarus Verilog, GTKWave |
| **Analog and RF** | Cadence Virtuoso, ngspice |
| **Languages** | Verilog, C / C++, Python, Tcl, Perl, AWK |

## 📊 Stats

<p align="center">
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=KNguyen260404&theme=radical" alt="Contributions in the last year" width="98%">
</p>
<p align="center">
  <img src="https://streak-stats.demolab.com?user=KNguyen260404&theme=radical&hide_border=true" alt="Contribution streak" height="180">
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=KNguyen260404&theme=radical" alt="Top languages by repository" height="180">
</p>

<p align="center"><i>Always learning and experimenting with new ideas in VLSI and hardware design.</i></p>

<img src="assets/footer.svg" alt="" width="100%">
