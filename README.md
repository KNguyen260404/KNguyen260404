<p align="center">
  <img src="assets/banner_chip.png" alt="Khoi Nguyen: Physical Design, Synthesis, Digital IC Design" width="100%">
</p>

<img src="assets/mascot.svg" align="right" width="200" alt="Chip mascot">

### 👋 Hi there, I'm Khoi Nguyen

I turn RTL into layouts, then try hard to prove they are right. My focus is **Synthesis** and **Physical Design**: floorplan, power plan, placement, CTS, routing, STA, and physical verification. I also design digital IPs, and RF and analog blocks.

<p>
  <img src="https://img.shields.io/badge/PDK-SkyWater%20130nm-06b6d4?style=for-the-badge&labelColor=1b0b3b" alt="SkyWater 130nm">
  <img src="https://img.shields.io/badge/Flow-RTL%20to%20GDSII-7c3aed?style=for-the-badge&labelColor=1b0b3b" alt="RTL to GDSII">
  <img src="https://img.shields.io/badge/Sky130%20layouts-1%20SoC%20%2B%203%20crypto%20IPs-c026d3?style=for-the-badge&labelColor=1b0b3b" alt="1 SoC and 3 crypto IPs">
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
| 🌟 **Promising Project**, 2nd Smart City IC Design Contest | **CAN Bus Attack Detection Chip on Cars** |
| 🎓 **Graduation thesis, 9.2 / 10** | [**ASCON_IP**](https://github.com/KNguyen260404/ASCON_IP): *Research and Design of a High-Performance ASCON Encryption Core Using ASIC Technology*<br>(Nghiên cứu và thiết kế lõi mã hóa ASCON hiệu năng cao sử dụng công nghệ ASIC) |

## 🚀 Flagship: Raven, a RISC-V mixed-signal SoC on Sky130

The efabless Raven SoC, rebuilt on an open 130 nm process with open-source tools, from RTL to a full-chip GDS with pad ring. Every analog block was designed from the transistor up.

<p align="center">
  <img src="assets/raven_chip.png" alt="Full-chip layout of Raven on Sky130 with 51 pads" width="85%">
</p>

| | |
|---|---|
| **What is inside** | PicoRV32 CPU, 1 KB SRAM, two 8-bit SAR ADCs, 8-bit DAC, 50 MHz PLL, LDO, bandgap, 3 clock sources, 51 pads |
| **Die** | 1940 × 1341 µm (2.60 mm²) |
| **Timing** | 50 MHz, setup and hold met at all 9 corners |
| **Verification** | Chip-level LVS clean; 0 antenna, 0 detail-route DRC; RTL-to-netlist LEC equivalent; gate-level simulation passed |
| **Still open** | Foundry signoff DRC and waivers. Not taped out |

## 🔐 Crypto IP cores: RTL to GDSII on Sky130

Three IPs, one gated flow. Each IP ships RTL, testbench, SDC, GDS, LEF, LIB, SPEF, and a full report covering the algorithm, the architecture, and signoff.

| IP | Function | Clock | Encrypt throughput | Die | Setup / hold WNS, 9 corners |
|---|---|---:|---:|---:|---:|
| [**ASCON_IP**](https://github.com/KNguyen260404/ASCON_IP) 🎓 | Ascon-128 AEAD, Hash, XOF | 150 MHz | 1,373 Mbps | 370 × 370 µm | +0.213 / +0.065 ns |
| [**DES_IP**](https://github.com/KNguyen260404/DES_IP) 🥉 | DES encrypt / decrypt | 150 MHz | 534 Mbps | 210 × 210 µm | +0.431 / +0.176 ns |
| [**AES_IP**](https://github.com/KNguyen260404/AES_IP) | AES-128 encrypt / decrypt | 62.5 MHz | 667 Mbps | 530 × 530 µm | +0.004 / +0.139 ns |

All three IPs are complete: **0** DRC, LVS, and antenna errors, **LEC equivalent**, and **0** mismatches in post-route gate-level simulation.

📄 Full reports (in Vietnamese): [ASCON](https://github.com/KNguyen260404/ASCON_IP/blob/main/README_ASCON_FULL_IP_CORE.md) · [DES](https://github.com/KNguyen260404/DES_IP/blob/main/README_DES_FULL_IP_CORE.md) · [AES](https://github.com/KNguyen260404/AES_IP/blob/main/README_AES_FULL_IP_CORE.md)

## 🧩 More projects

- **High-Performance Cryptography on GPU**: *Implementation of High-Performance ASCON Security Algorithm for Facial Security Video Streaming System on Tensor Core-Integrated GPU.* Lightweight cryptography, CUDA and Tensor Core optimization, secure video streaming.
- **CAN Bus Security Chip for Smart Cities**: *Design of CAN Bus Attack Detection Chip on Cars.* Hardware-level CAN bus intrusion detection for automotive security. Related repo: [CANBUS_IDS_SoC](https://github.com/KNguyen260404/CANBUS_IDS_SoC), a hardware Random Forest for the same task.
- **Open-Source RF IC Design** 🥉: *Research and Design of RF ICs for Wireless Applications Using Open Source Software Tools.*
- **RF and analog circuit library**: 30 RF topics at transistor level, including LNAs, mixers, VCOs, PAs, and PLLs.
- **Physical Design knowledge base**: 690 questions and answers across 19 areas, from floorplan to ECO, plus lessons learned from real bugs.
- **[CPU_32bit_verilog](https://github.com/KNguyen260404/CPU_32bit_verilog)**: 5-stage pipelined RV32I processor.
- **[Smart_parking_system_verilog](https://github.com/KNguyen260404/Smart_parking_system_verilog)**: digital parking controller in Verilog.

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
