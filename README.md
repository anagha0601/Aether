# Aether

An AI infrastructure & GPU systems research platform, built from first principles over a 25-week program.

Aether combines hardware telemetry, thermal modeling, cluster simulation and energy-aware GPU scheduling into one system that predicts and optimizes how workloads use compute, power and heat.

## Roadmap

| Milestone | Week | Description |
|---|---|---|
| ThermoPilot Alpha | 4 | CPU, memory, power and temperature telemetry |
| ThermoPilot Intelligence | 8 | Thermal prediction, anomaly detection, recommendations |
| ThermalSim | 12 | Multi-server power/thermal simulation (SimPy) |
| GPUFlow Alpha | 16 | GPU cluster scheduling: FCFS, SJF, bin packing, energy-aware |
| Aether prototype | 20 | Prediction + optimization + MPC control, integrated |
| Aether v1.0 | 25 | Research release, reproducible experiments, manuscript |

## Structure

    aether/
      hardware-profiler/   # telemetry scripts (CPU, memory, power, thermal)
      research/            # paper summaries and research notes
      documentation/       # engineering notes, experiment log, reports

## Status

🟢 Week 1: Hardware profiler v0.1

## Tech

Python · psutil · NumPy · scikit-learn · SimPy · FastAPI · OR-Tools · Streamlit

## Research foundations

Brooks et al. (2000), Skadron et al. (2003), DeepRM (OSDI '16), Tiresias (NSDI '19), Gavel (OSDI '20), Pollux (OSDI '21)
