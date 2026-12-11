# MIST Barium Cavity

Control, monitoring and experiment software for a **trapped barium-ion
microcavity experiment** at Duke University.

The experiment combines a cryogenic vacuum system, an RF ion trap, ablation
loading, and an [ARTIQ](https://m-labs.hk/experiment-control/artiq/) control
system. Each subsystem has its own service. A single web console brings them
together for day-to-day operation.

## System overview

```mermaid
flowchart LR
    console["Web controller<br/>(local operator console)"]
    cryo["Cryostat control<br/>Raspberry Pi"]
    ablation["Ablation loading<br/>Falcon 157 laser + cameras"]
    artiq["ARTIQ web dashboard"]
    exp["Barium microcavity<br/>ARTIQ experiments"]
    rf["Trap RF amplitude lock<br/>Red Pitaya + SG382"]

    console --> cryo
    console --> ablation
    console --> artiq
    artiq --> exp
    rf -. stabilises trap RF .-> exp
```

## Repositories

| Project | What it does |
|---|---|
| [Ablation-control](https://github.com/MIST-Barium-Cavity-Chamber/Ablation-control) | Windows service and browser UI for ablation loading: Falcon 157 laser control, plus live views of the ion/trap camera and the target-alignment camera with exposure and gain settings. |
| [Artiq-Web-Dashboard](https://github.com/MIST-Barium-Cavity-Chamber/Artiq-Web-Dashboard) | FastAPI + React dashboard that runs on the ARTIQ computer. It covers experiments, hardware (TTL / Urukul / Zotino), presets, the schedule, run history, HDF5 results and logs, and includes a source editor. |
| [cryo-control-RPi](https://github.com/GyeonghunKim/cryo-control-RPi) | Hardware control and monitoring for the cryostat on a Raspberry Pi: Lakeshore 336 temperatures and heaters, vacuum pressure, compressor and cold head, safety interlocks, and CSV logging. |
| [barium-microcavity-artiq](https://gitlab.com/duke-artiq/system-code/barium-microcavity/barium-microcavity-artiq) *(GitLab)* | ARTIQ device database, experiment repository and analysis code for the barium microcavity setup. |

Two more projects are in development: the **web controller**, a local console
that combines the cryostat, ablation and ARTIQ views, and the **trap RF
amplitude lock**, a PyRPL PID loop on a Red Pitaya that stabilises the trap RF
through the SG382's external-AM input.

## Working in these repositories

- Each repository's README covers its setup and deployment.
- Lab-specific settings (addresses, device serials, credentials) belong in local
  config files, not in commits.
- These services control live lab hardware. Before you change or restart one
  that is in use, check with whoever is running the experiment.
- Open an issue or pull request in the relevant repository. Changes are reviewed
  before they are deployed to lab machines.
