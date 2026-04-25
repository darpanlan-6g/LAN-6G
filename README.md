# 3GPP 6G NR Digital Twin — FR3 V2X @ 24 GHz + NetAnim

An NS-3 simulation modeling a **6G New Radio (NR) Vehicle-to-Everything (V2X)** network operating in the **FR3 band (24 GHz)** with full NetAnim visualization support. The simulation covers urban mobility, multi-service traffic (URLLC, eMBB, mMTC), and 3GPP KPI compliance checking.

---

## Features

- **FR3 @ 24 GHz** radio configuration with 200 MHz bandwidth and 32×32 MIMO antenna arrays
- **V2X node types**: Cars, Trucks, Emergency vehicles, Pedestrians, Road Side Units (RSUs)
- **3 service classes**: URLLC (ultra-low latency), eMBB (high throughput), mMTC (massive IoT)
- **Realistic urban environment**: 8 buildings with material-specific RF penetration/reflection loss
- **Mobility models**: Constant velocity (vehicles), Random walk (pedestrians), Figure-8 waypoints (pedestrians)
- **Handover detection** and logging between cells
- **NetAnim XML output** for graphical animation playback
- **9 CSV output files** for post-processing and analysis

---

## Requirements

- [NS-3](https://www.nsnam.org/) with the following modules:
  - `nr-module` (5G NR / LENA-NR)
  - `netanim-module`
  - `flow-monitor-module`
  - `spectrum-module`
  - `mobility-module`
  - `internet-module`
  - `applications-module`
- C++17 or later
- NetAnim (for visualization)

---

## Building

Copy the file into your NS-3 scratch directory and build:

```bash
cp my-program.cc ~/ns-3-dev/scratch/
cd ~/ns-3-dev
./ns3 build
```

---

## Running

```bash
./ns3 run scratch/my-program
```

### Command-Line Options

| Parameter     | Default              | Description                      |
|---------------|----------------------|----------------------------------|
| `frequency`   | `24.0e9` Hz          | Carrier frequency                |
| `bandwidth`   | `200.0e6` Hz         | Channel bandwidth                |
| `txPower`     | `40.0` dBm           | Transmit power                   |
| `antennaGain` | `22.0` dBi           | Antenna gain                     |
| `simTime`     | `20` seconds         | Simulation duration              |
| `streams`     | `12`                 | Number of application flows      |
| `traces`      | `false`              | Enable detailed NS-3 NR traces   |
| `animFile`    | `fr3_v2x_24ghz.xml`  | NetAnim output filename          |

Example with custom parameters:

```bash
./ns3 run "scratch/my-program --simTime=30 --txPower=43 --traces=true"
```

---

## Network Topology

| Node Type         | Count | Color in NetAnim | Description                        |
|-------------------|-------|------------------|------------------------------------|
| gNB (base station)| 5     | 🔵 Blue          | Stationary, 15 m height            |
| Cars              | 7     | 🟢 Green         | 70–95 km/h eastbound               |
| Trucks            | 2     | 🟠 Orange        | 60–65 km/h                        |
| Emergency vehicle | 1     | 🔴 Red           | 120 km/h                           |
| Pedestrians       | 5     | 🟣 Purple        | Random walk + figure-8 paths       |
| RSUs              | 2     | 🟡 Yellow        | Stationary at x=30m and x=70m     |
| Remote Host       | 1     | ⚫ Grey          | Internet/cloud server              |

---

## Output Files

After the simulation completes, 9 files are generated:

| # | File                   | Description                                      |
|---|------------------------|--------------------------------------------------|
| 1 | `fr3_v2x_24ghz.xml`   | NetAnim animation file ⭐                        |
| 2 | `sinr_trace.csv`       | SINR values per UE over time                     |
| 3 | `position_trace.csv`   | Node positions and speeds at 100 ms intervals    |
| 4 | `channel_quality.csv`  | RSRP, RSRQ, CQI per UE                          |
| 5 | `nr_flow_results.csv`  | Per-flow throughput, latency, packet loss        |
| 6 | `rf_config.csv`        | RF configuration summary                         |
| 7 | `service_qos_stats.csv`| QoS metrics per service type (URLLC/eMBB/mMTC)  |
| 8 | `handover_log.csv`     | Handover events with timestamps and SINR         |
| 9 | `v2x_metrics.csv`      | V2X-specific metrics                             |

---

## Viewing the Animation

```bash
cd ~/ns-3-dev/netanim/build
./NetAnim ~/ns-3-dev/fr3_v2x_24ghz.xml
```

---

## 3GPP KPI Targets

| Service | Metric      | Target      |
|---------|-------------|-------------|
| URLLC   | Latency     | < 10 ms     |
| eMBB    | Throughput  | > 50 Mbps   |
| mMTC    | Delivery    | Packets delivered |

KPI compliance is printed to the console at the end of each run.

---

## FR3 @ 24 GHz Advantages

Compared to mmWave (FR2, 28+ GHz):

- ~25% lower building penetration loss
- Better propagation and wider cell coverage
- Lower atmospheric absorption
- Improved NLOS (non-line-of-sight) performance

---

## Project Structure

```
my-program.cc
├── InitializeBuildings()       — Urban RF environment setup
├── SinrTraceCallback()         — SINR measurement and handover detection
├── LogPositions()              — Periodic position logging (100 ms)
├── PacketTxCallback()          — Packet transmission counter
├── PacketRxCallback()          — Packet reception counter
├── GetFigure8Position()        — Lemniscate trajectory for pedestrians
├── PrintFlowStatistics()       — Console output of KPIs
├── SaveFlowResultsToCSV()      — Flow stats to CSV
├── SaveServiceQoSStats()       — Per-service QoS to CSV
├── SaveRFConfiguration()       — RF config to CSV
└── main()                      — Simulation setup and execution (Steps 1–12)
```

---

## License

This project is intended for research and educational use with NS-3.
