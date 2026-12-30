# Colin Ayrton

Electrical fault-finding and industrial automation specialist (25+ years) building hands-on FPGA, embedded, and test-instrumentation systems.

### Focus areas
- **FPGA & RTL bring-up:** Stratix V (PCIe Gen3, DDR3-1600 ECC, custom inference accelerators) and Artix-7 open-source toolchains (`yosys` / `nextpnr-xilinx`)
- **Instrumentation & protocol RE:** Linux drivers, serial/optical acquisition tools, and automated test benches for industrial hardware
- **Multi-sensor embedded systems:** radiometric thermal + RGB payloads, GPS/PPS time sync, stereo calibration, and BLE telemetry

### Projects
| Repository | Focus |
|---|---|
| [`fluke43b`](https://github.com/random-glitch/fluke43b) | Linux driver, CLI, and SQLite/InfluxDB logger for the Fluke 43B Power Quality Analyzer over its optical IR serial link (protocol RE, binary waveform & harmonics decoders, offline tests) |
| [`storey-ddr3`](https://github.com/random-glitch/storey-ddr3) | Hardware-timed DDR3-1600 ECC bandwidth, random-access latency, integrity, and thermal/power benchmark for the Stratix V Storey Peak (Catapult v2) FPGA card |
| [`arty-miner`](https://github.com/random-glitch/arty-miner) | Open-source Artix-7 FPGA synthesis (`yosys`/`nextpnr-xilinx`/`prjxray`), multi-lane RTL timing closure, UART protocol, and HW/SW verification bridge |
| [`thermal-pod`](https://github.com/random-glitch/thermal-pod) | Multi-sensor radiometric thermal + RGB UAV payload stack: Raspberry Pi recorder, BLE GATT, GPS+PPS time sync, MCAP logging, stereo calibration, mission planner, and Android apps |
