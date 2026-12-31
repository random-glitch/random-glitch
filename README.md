# Colin Ayrton

Hardware and systems software developer focused on **AI/ML on FPGA**, **embedded Linux**, **sensors & IoT**, **instrumentation**, **reverse engineering**, and **industrial automation**.

### Focus areas
- **AI/ML & custom FPGA systems:** Stratix V RTL accelerators (PCIe Gen3 x8 DMA, DDR3-1600 ECC, on-chip learning & neuromorphic simulation) and Artix-7 open-source synthesis (`yosys` / `nextpnr-xilinx`)
- **Embedded Linux & firmware:** Buildroot A/B fail-safe platforms, mainline Linux kernel/device-tree porting, out-of-tree GPU bring-up, and low-power MCU/LoRaWAN trackers
- **Sensors, IoT, instrumentation & RE:** optical/serial protocol reverse engineering, Linux drivers, RF bench characterisation (NanoVNA, PlutoSDR), radiometric thermal + RGB multi-sensor payloads, and industrial automation tooling

### Projects
| Repository | Focus |
|---|---|
| [`fly-brain-fpga`](https://github.com/random-glitch/fly-brain-fpga) | Whole-brain *Drosophila* connectome simulation (`138,639` neurons, `15.1M` FlyWire v783 synapses) with live on-chip associative odour learning targeting a single Stratix V FPGA card *(Phase 0 reproduction PASS)* |
| [`awake-asleep`](https://github.com/random-glitch/awake-asleep) | Custom Stratix V FPGA ML inference & continual-learning accelerator over PCIe Gen3 x8 DMA + DDR3 (`263.6 tok/s` across 3 cards, 0 mismatches vs golden model, live on-card learning + nightly sleep) |
| [`skw92-hub`](https://github.com/random-glitch/skw92-hub) | Buildroot A/B embedded Linux platform for a 64 MB RAM / 16 MB flash MIPS Wi-Fi module (SKW92A / MT7628NN) with SHA-256 slot rollback, hardware watchdog, self-healing JFFS2, and hardware-tested fault injection |
| [`jetson-nano-mainline`](https://github.com/random-glitch/jetson-nano-mainline) | Mainline Linux 6.18.57 and Debian 13 arm64 on NVIDIA Jetson Nano 4 GB with working OpenGL 4.3 GPU compute (`nouveau`/Mesa `nvc0`), 15 kernel/`nvgpu` patches, and dated hardware bring-up logs |
| [`steval-strkt01`](https://github.com/random-glitch/steval-strkt01) | 24 firmware patches and PlutoSDR/NanoVNA bench tooling bringing ST's STEVAL-STRKT01 LoRaWAN tracker onto AU915 FSB2 (TTN Australia), including Stop-mode RTC tick carry and LIS2DW12 motion wake |
| [`storey-ddr3`](https://github.com/random-glitch/storey-ddr3) | Hardware-timed DDR3-1600 ECC bandwidth, random-access latency, integrity, and thermal/power benchmark for the Stratix V Storey Peak (Catapult v2) FPGA card |
| [`fluke43b`](https://github.com/random-glitch/fluke43b) | Linux driver, CLI, and SQLite/InfluxDB logger for the Fluke 43B Power Quality Analyzer over its optical IR serial link (protocol RE, binary waveform & harmonics decoders, offline tests) |
| [`thermal-pod`](https://github.com/random-glitch/thermal-pod) | Multi-sensor radiometric thermal + RGB UAV payload stack: Raspberry Pi recorder, BLE GATT, GPS+PPS time sync, MCAP logging, stereo calibration, mission planner, and Android apps |
| [`arty-miner`](https://github.com/random-glitch/arty-miner) | Open-source Artix-7 FPGA synthesis (`yosys`/`nextpnr-xilinx`/`prjxray`), multi-lane RTL timing closure, UART protocol, and HW/SW verification bridge |
