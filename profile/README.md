# MIST Barium Cavity

Control, monitoring and experiment software for a **trapped barium-ion
microcavity experiment** at Duke University.

The experiment combines a cryogenic vacuum system, an RF ion trap, ablation
loading, lasers stabilised by a wavemeter, and an
[ARTIQ](https://m-labs.hk/experiment-control/artiq/) control system. The work is
split across six computers and several independent networked instruments. A web
console on the main desktop brings them together for day-to-day operation.

## System overview

```mermaid
flowchart LR
    subgraph computers["Control computers"]
        main["Main Desktop<br/>web controller"]
        artiq["ARTIQ Control Desktop<br/>.158"]
        cryo["Cryo Control RPi<br/>.159"]
        source["Source Control RPi<br/>.157"]
        ablation["Ablation Control RPi<br/>.192"]
        wavemeter["Wavemeter Control Desktop<br/>.139"]
    end

    subgraph instruments["Independent subsystems"]
        cam["Ion imaging camera<br/>.154"]
        moku["Moku:Lab<br/>.156"]
        rp["RF lock Red Pitaya<br/>.136"]
        sg["SG382 trap RF source<br/>.155"]
        t493["Cavity 493 Toptica<br/>.113"]
        tref["Reference 493/650 Toptica<br/>.135"]
    end

    main --> artiq
    main --> cryo
    main --> ablation
    ablation --> cam
    source --> t493
    source --> tref
    rp -- "PID → external AM" --> sg
```

All addresses are on the lab network `10.236.88.0/24`. The diagram shows only
the last octet.

## Control computers

| # | Machine | Address | Account | Role | Software |
|---|---|---|---|---|---|
| 1 | **Main Desktop** | — | — | Operator console. Runs the local web controller that combines the cryostat, ablation and ARTIQ views, and the SSH connection test page. | Web controller *(not yet on GitHub)*, [infrastructure-manager](https://github.com/MIST-Barium-Cavity-Chamber/infrastructure-manager) |
| 2 | **ARTIQ Control Desktop** | `10.236.88.158` | `gyeonghun-artiq` | Runs the ARTIQ master, the experiment repository and the ARTIQ web dashboard backend. | [Artiq-Web-Dashboard](https://github.com/MIST-Barium-Cavity-Chamber/Artiq-Web-Dashboard), [barium-microcavity-artiq](https://gitlab.com/duke-artiq/system-code/barium-microcavity/barium-microcavity-artiq) *(GitLab)* |
| 3 | **Cryo Control Raspberry Pi** | `10.236.88.159` | `gyeonghun` | Cryostat control and monitoring: Lakeshore 336 temperatures and heaters, vacuum pressure, compressor and cold head, safety interlocks, CSV logging. | [cryo-control-RPi](https://github.com/GyeonghunKim/cryo-control-RPi) |
| 4 | **Source Control Raspberry Pi** | `10.236.88.157` | `gyeonghun` | Controls the light and RF sources through a web UI and REST API on port 5000 (with a Python client). Lasers: the Ba-138 493 nm and 493/650 nm reference Topticas (current, temperature, piezo, scan), the Ba-138 650 nm AOSense laser, and the Ba-138 403 nm diode (LDC501 current). RF and signal sources: an SRS SG382, a LabBrick LMS-602D and a Rigol DG4102. Slots for 553, 614, 1762 and 2052 nm lasers are placeholders. | [ba-cavity-source-control](https://github.com/GyeonghunKim/ba-cavity-source-control) |
| 5 | **Ablation Control Raspberry Pi** | `10.236.88.192` | `gyeonghun` | Ablation loading: Falcon 157 laser control, plus live views of the ion/trap camera and the target-alignment camera. | [Ablation-control](https://github.com/MIST-Barium-Cavity-Chamber/Ablation-control) |
| 6 | **Wavemeter Control Desktop** | `10.236.88.139` | `rayqu` | HighFinesse wavemeter readout. Runs a wavemeter API (`:8010`) and a wavemeter dashboard (`:5000`), plus an ion-loading camera UI (`:8000`). Shared with other lab members. | [wavemeter-dashboard-hj](https://github.com/honggij/wavemeter-dashboard-hj), [hj-ion-loading-webui](https://github.com/honggij/hj-ion-loading-webui) |

## Independent subsystems

These instruments have their own addresses on the lab network. Some are driven
by one of the computers above, as noted.

| Instrument | Address | Purpose |
|---|---|---|
| **Ion imaging camera** (Point Grey Blackfly GigE) | `10.236.88.154` | Ion and trap imaging. Shown in the ablation loading view. |
| **Moku:Lab** | `10.236.88.156` | Liquid Instruments multi-function instrument. |
| **RF Lock Red Pitaya** | `10.236.88.136` | Runs a PyRPL PID loop on the trap RF pickoff to stabilise the trap RF amplitude. |
| **SG382 Trap RF Source** | `10.236.88.155` | Trap RF signal generator. Its amplitude is set through the external-AM input, driven by the Red Pitaya lock. |
| **Barium Cavity 493 Toptica** | `10.236.88.113` | Ba-138 493 nm laser (laser 2). Controlled from the Source Control Pi. |
| **Reference 493/650 Toptica** | `10.236.88.135` | Two-laser controller: 650 nm reference (laser 1) and 493 nm reference (laser 2). Controlled from the Source Control Pi. |

The trap RF amplitude lock (Red Pitaya + SG382) is in development and not yet
on GitHub.

## Working in these repositories

- Each repository's README covers its setup and deployment.
- Device serials, credentials and machine-specific settings belong in local
  config files, not in commits.
- These services control live lab hardware. Before you change or restart one
  that is in use, check with whoever is running the experiment.
- Open an issue or pull request in the relevant repository. Changes are reviewed
  before they are deployed to lab machines.
