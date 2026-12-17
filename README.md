# New Assembly Line - Simulator Dashboard

A discrete-event simulator for a six-station manual assembly line, with a Streamlit dashboard for running single simulations and batch scenario sweeps.

Built jointly, as equal contributors, by Vedant Naik ([@naikv0889](https://github.com/naikv0889)) and Ayoub ([@AyoubHeydarzade](https://github.com/AyoubHeydarzade)). This repository is Vedant's fork of [AyoubHeydarzade/New-assembly-line](https://github.com/AyoubHeydarzade/New-assembly-line); it adds a `.devcontainer` configuration and is the source of the hosted demo below.

**Hosted demo:** <https://new-assembly-line-dkdhkwbckap.streamlit.app> (Streamlit Community Cloud, deployed from this fork's `main` branch). Free-tier apps sleep when idle: if you see a sleep page, click the wake-up button and give the app a minute to start.

## What it models

- **Six stations in series** (defaults: kitting, fasteners, alignment, torque, QC/pack, palletize). Each station has a mean cycle time, a coefficient of variation and a base defect risk; cycle times are drawn from a lognormal distribution.
- **Five buffers** between stations with configurable capacities. A capacity of `0` means no buffer: an item waits at its station until the next one is free.
- **Synthetic sensor signals** logged with every event: camera frames (with a configurable dropout probability and a confidence score) and wearable readings (heart rate, HRV and a posture-risk score that rises with simulated fatigue). These are generated, not read from real devices.
- **Quality check** at the last station: the defect probability is the sum of station defect risks, increased by the item's average posture risk and capped at 80%.

## Dashboard

Set the horizon, random seed, camera dropout, buffer capacities and per-station parameters in the sidebar, then start a run.

- **KPIs:** throughput per hour, completed units, first-pass yield, bottleneck station (highest mean observed cycle time), camera frames OK and wall-clock run time.
- **Tabs:** Production (cycle-time stats and recent events), Buffers & Inventory, Quality & Sensors (defects, camera health and generated alerts), Timeline, Config Snapshot (with CSV export of the event log) and Scenarios (batch).
- **Scenarios (batch):** sweep buffer layouts, camera dropout values and station 3 mean cycle times over several replications, then compare throughput (mean and standard deviation), mean first-pass yield and mean camera frame rate per scenario, with CSV export.

## Run locally

Requires Python 3 (the dev container uses 3.11).

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
streamlit run app.py
```

Streamlit serves the app at <http://localhost:8501>. The `.devcontainer` configuration installs the same requirements and starts the app automatically in GitHub Codespaces or a VS Code dev container.

## Files

| File | Purpose |
| --- | --- |
| `manual_line_sim.py` | Simulation engine (`ManualLineSim`), synthetic sensors, default line and `ExperimentHarness` for batch replications |
| `app.py` | Streamlit dashboard |
| `requirements.txt` | `streamlit`, `pandas`, `numpy` |
| `.devcontainer/devcontainer.json` | Dev container / Codespaces setup |

## Related repository

[naikv0889/Discrete-Event-Simulation](https://github.com/naikv0889/Discrete-Event-Simulation) holds a copy of the same simulator, with the dashboard saved as `dashboard_app.py`.
