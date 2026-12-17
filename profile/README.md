# MIST Barium Cavity

Control, monitoring and experiment software for a **trapped barium-ion
microcavity experiment** at Duke University.

The experiment combines a cryogenic vacuum system, an RF ion trap, ablation
loading, a set of lasers locked to a wavemeter, and an
[ARTIQ](https://m-labs.hk/experiment-control/artiq/) control system. The work is
split across seven computers and several networked instruments. Each lab
machine runs its own API-only service. The **Web Controller** on the Main
Desktop is the one user interface: its gateway relays every service, so
day-to-day operation happens in one browser tab.

**Contents:**
[Overview](#system-overview) ·
[Network map](#network-map) ·
[Control computers](#control-computers) ·
[Lasers](#lasers) ·
[Locks](#locks) ·
[Trap RF](#trap-rf-chain) ·
[Instruments](#networked-instruments) ·
[Remote access](#remote-access) ·
[Repositories](#repositories) ·
[Working rules](#working-rules)

## System overview

```mermaid
flowchart LR
    subgraph computers["Control computers"]
        main["Main Desktop<br/>Web Controller :8787"]
        artiq["ARTIQ Control Desktop<br/>.158"]
        cryo["Cryo Control RPi<br/>.159"]
        source["Source Control RPi<br/>.157"]
        ablation["Ablation Control RPi<br/>.192"]
        optromix["Optromix 553 Control RPi<br/>.193"]
        wavemeter["Wavemeter Control Desktop<br/>.139"]
    end

    subgraph instruments["Networked instruments"]
        kasli["ARTIQ Kasli core<br/>.213"]
        cam["Ion imaging camera<br/>.154"]
        sg["SG382 trap RF source<br/>.155"]
        t493["Toptica DLC pro<br/>.113"]
        tref["Toptica DLC pro (reference)<br/>.135"]
        rp["RF lock Red Pitaya<br/>.136"]
        moku["Moku:Lab<br/>.156"]
    end

    main -- "/api/artiq → :8001" --> artiq
    main -- "/api/cryo → :8000" --> cryo
    main -- "/api/ablation → :8157 (key)" --> ablation
    main -- "/api/sources → :5000 (key)" --> source
    main -- "/api/wavemeter → :8010" --> wavemeter
    artiq --> kasli
    ablation --> cam
    source --> t493
    source --> tref
    source --> sg
    source -- ":8553 (key)" --> optromix
    source -- "locks" --> wavemeter
    optromix -- "channel 3" --> wavemeter
    wavemeter -- "493 nm lock" --> t493
    rp -- "PID → external AM" --> sg
```

All addresses are on the lab network `10.236.88.0/24`; the diagram shows only
the last octet. Arrows point from client to server. The services are API-only
and none has its own web page for operators.

## Network map

A quick reference for every address in the experiment.

| Address | Name | Kind | SSH alias | Account |
|---|---|---|---|---|
| `10.236.88.113` | Barium Cavity Toptica DLC pro | Laser controller | — | — |
| `10.236.88.135` | Reference Toptica DLC pro | Laser controller | — | — |
| `10.236.88.136` | RF Lock Red Pitaya | FPGA board | — | — |
| `10.236.88.139` | Wavemeter Control Desktop | Windows PC (shared) | `wavemeter-control` | `rayqu` |
| `10.236.88.154` | Ion imaging camera | GigE camera | — | — |
| `10.236.88.155` | SG382 Trap RF Source | Signal generator | — | — |
| `10.236.88.156` | Moku:Lab | Multi-function instrument | — | — |
| `10.236.88.157` | Source Control Raspberry Pi | Debian 13 (arm64) | `source-control` | `gyeonghun` |
| `10.236.88.158` | ARTIQ Control Desktop | Ubuntu 22.04 (x86_64) | `artiq-control` | `gyeonghun-artiq` |
| `10.236.88.159` | Cryo Control Raspberry Pi | Debian 13 (arm64) | `cryo-control` | `gyeonghun` |
| `10.236.88.192` | Ablation Control Raspberry Pi | Debian 13 (arm64) | `ablation-control` | `gyeonghun` |
| `10.236.88.193` | Optromix 553 Control Raspberry Pi | Debian 13 (arm64) | `optromix-control` | `gyeonghun` |
| `10.236.88.213` | ARTIQ Kasli core device | ARTIQ core | — | — |

The SSH aliases are the names used in
[infrastructure-manager](https://github.com/MIST-Barium-Cavity-Chamber/infrastructure-manager);
see [Remote access](#remote-access).

## Control computers

### 1. Main Desktop

The operator console. Nobody needs to sit at the other machines for routine
work.

- **Web Controller** (local, port `8787`, loopback only): a React app with a
  FastAPI gateway that relays each lab service under its own route.

  | Page | Route | Service |
  |---|---|---|
  | Cryostat (monitoring, control, events, configuration) | `/api/cryo` | Cryo Control Pi `:8000` |
  | Ablation loading (laser, cameras, power calibration, knife-edge, fluence) | `/api/ablation` | Ablation Control Pi `:8157` |
  | ARTIQ (experiments, hardware, presets, schedule, run history, results, logs, source editor) | `/api/artiq` | ARTIQ Control Desktop `:8001` |
  | Sources (devices and locks) | `/api/sources` | Source Control Pi `:5000` |
  | Wavemeter | `/api/wavemeter` | Wavemeter Control Desktop `:8010` |

  The gateway keeps the remote API keys out of the browser. Every command that
  changes hardware goes through a confirmation dialog, is never retried
  automatically, and a timeout is reported as "outcome unknown". A Thorlabs
  PM400 energy meter on USB is read locally for ablation power calibration. A
  supervisor restarts the server if it exits, and it starts automatically at
  Windows login.
  Repository: [BariumCavityWebController](https://github.com/MIST-Barium-Cavity-Chamber/BariumCavityWebController).
- **Infrastructure Manager** (local, port `8790`, loopback only): a page that
  checks SSH login and service ports on every lab machine, and lists what each
  machine runs and which devices it drives (listed only; the page never
  contacts instruments).
  Repository: [infrastructure-manager](https://github.com/MIST-Barium-Cavity-Chamber/infrastructure-manager).

### 2. ARTIQ Control Desktop — `10.236.88.158`

Runs the experiment sequencer and its API server.

| | |
|---|---|
| **Account / alias** | `gyeonghun-artiq` · `ssh artiq-control` |
| **OS** | Ubuntu 22.04, x86_64 |
| **Services** | `artiq-master` and `artiq-web-backend`, plus the `artiq-web-healthcheck` and `artiq-master-log-trim` timers (systemd **user** units; check with `systemctl --user status`) |
| **Ports on the LAN** | `8001` ARTIQ API |
| **Loopback only** | ARTIQ master ports `1066`, `1067`, `3250`, `3251` |
| **Core device** | Kasli at `10.236.88.213`: 2 Urukul (8 DDS channels), 1 Zotino, 1 Sampler, 16 TTL |
| **Environment** | Nix flake dev shell (`nix develop`); don't run the API from a conda environment |
| **Internet** | None. Code reaches this machine from the Main Desktop, not from GitHub |
| **Repositories** | [Artiq-Web-Dashboard](https://github.com/MIST-Barium-Cavity/Artiq-Web-Dashboard) (API server), [barium-microcavity-artiq](https://github.com/MIST-Barium-Cavity-Chamber/barium-microcavity-artiq) (experiments and `device_db.py`) |

The API covers the experiment library and pinned experiment versions, argument
editing, submit and stop, TTL / Urukul / Zotino hardware settings, AOM
presets, the run queue, HDF5 result previews and downloads, logs, live plots
and experiment source editing. Hardware and preset writes need a signed-in
session. Every real submission is recorded with its code version, source hash
and arguments, and linked to its RID and result file.

`barium-microcavity-artiq` is worked on in GitHub (`main`) and mirrored to the
[duke-artiq GitLab](https://gitlab.com/duke-artiq/system-code/barium-microcavity/barium-microcavity-artiq)
(`master`), which is used for ARTIQ hardware builds. The master's
`dataset_db.pyon`, `last_rid.pyon`, `results/` and `logs/` on this machine are
live state and run data, not source.

### 3. Cryo Control Raspberry Pi — `10.236.88.159`

Controls and monitors the cryostat.

| | |
|---|---|
| **Account / alias** | `gyeonghun` · `ssh cryo-control` |
| **OS** | Debian 13, arm64 |
| **How it runs** | User service `cryo-tmux.service` keeps the tmux session `cryo` alive. It runs the API and a monitor that polls every 60 s |
| **Ports on the LAN** | `8000` cryo API (an API key can be required), `5900` VNC (wayvnc) |
| **Repository** | [Cryo-control](https://github.com/MIST-Barium-Cavity-Chamber/Cryo-control) |

Hardware: LakeShore 336 temperature controller (temperatures, heater output and
range), a Granville-Phillips cold-cathode vacuum gauge, the Sumitomo F-70L
compressor and cold head, the scroll pump (relay), an SHT31 environment sensor
and two ADXL355 accelerometers for vibration. Readings are logged to SQLite and
rotating CSV files.

To watch the live process, run `ssh -t cryo-control tmux attach -t cryo` and
detach with `Ctrl+B`, `D`. **Don't press `Ctrl+C` in that session**: it stops
the cryo process.

### 4. Source Control Raspberry Pi — `10.236.88.157`

Controls the lasers, RF sources and locks. See [Lasers](#lasers) and
[Locks](#locks).

| | |
|---|---|
| **Account / alias** | `gyeonghun` · `ssh source-control` |
| **OS** | Debian 13, arm64 |
| **How it runs** | System service `ba-cavity-source-control.service`, a watchdog that keeps the tmux session `ba-cavity-source-control` running. The app is Flask served by Gunicorn |
| **Ports on the LAN** | `5000` REST API. Every request except health and the docs needs the shared API key |
| **API** | `http://10.236.88.157:5000/api/v1`, documented at `/api/docs`; Python client `BariumCavityClient` |
| **Repository** | [Source-control](https://github.com/MIST-Barium-Cavity-Chamber/Source-control) |

Besides the lasers, it drives an SRS SG382 (trap RF; frequency, power, output)
over the LAN and a LabBrick LMS-602D (frequency, power, output, PLL lock) over
USB. It is a client of the Optromix 553 Pi and of the wavemeter API for the
locks it manages.

### 5. Ablation Control Raspberry Pi — `10.236.88.192`

Loads ions by laser ablation and streams the cameras used for it.

| | |
|---|---|
| **Account / alias** | `gyeonghun` · `ssh ablation-control` |
| **OS** | Debian 13, arm64 |
| **How it runs** | User service `ablation-loading.service` |
| **Ports on the LAN** | `8157` API on `10.236.88.192`. LAN requests need the shared API key; without it the Pi answers 403. The Pi's own fallback page listens on loopback only |
| **Repository** | [Ablation-control](https://github.com/MIST-Barium-Cavity-Chamber/Ablation-control) |

Controls the Falcon 157 ablation laser (USB serial: connection, pulse mode,
time limits, Q-switch, current) and streams two cameras:

- **Ion / trap imaging:** Point Grey Blackfly BFLY-PGE-23S6M GigE camera at
  `10.236.88.154`, 1920 × 1200 monochrome, with exposure, gain and frame-rate
  control.
- **Target alignment:** Thorlabs DCx C1285R12M on USB, 1280 × 1024
  monochrome.

Neither the laser nor the cameras start automatically when the service starts.
To open the Pi's fallback page from another machine, tunnel its loopback port:
`ssh -N -L 127.0.0.1:8157:127.0.0.1:8157 ablation-control`, then browse to
`http://127.0.0.1:8157/`.

### 6. Optromix 553 Control Raspberry Pi — `10.236.88.193`

Runs the 553 nm fiber laser and its temperature controller.

| | |
|---|---|
| **Account / alias** | `gyeonghun` · `ssh optromix-control` |
| **OS** | Debian 13, arm64 |
| **How it runs** | User services `optromix-553.service` (the API) and `optromix-trendlog.service` (a separate read-only trend log, one CSV row every 5 s) |
| **Ports on the LAN** | `8553` API under `/api/v1`. Reads are open; commands need the shared API key |
| **Repository** | [Optromix-553](https://github.com/MIST-Barium-Cavity-Chamber/Optromix-553) |

Hardware on USB serial: the Optromix DSY-553 fiber laser (553.7 nm, Modbus RTU)
and an Arroyo 6305 TEC. The service also runs a 553 nm frequency lock that
steers the TEC setpoint from wavemeter channel 3. The Web Controller reaches it
through the Source Control Pi (`/api/sources`), not directly. A separate
`power553` logger on a Windows PC records the laser power with a Thorlabs PM400.

### 7. Wavemeter Control Desktop — `10.236.88.139`

Reads out the HighFinesse wavemeter and runs the wavemeter lock. **This machine
is shared with another group.**

| | |
|---|---|
| **Account / alias** | `rayqu` · `ssh wavemeter-control` |
| **OS** | Windows (OpenSSH server) |
| **How it runs** | Scheduled task `WavemeterControl` starts the API hidden at login (it needs the desktop session, so not as a service or over SSH). `WavemeterHighFinesseAtLogon` starts the HighFinesse software. The old `WavemeterAPI8010*` tasks are disabled |
| **Ports on the LAN** | `8010` wavemeter API (reads open, writes need a token). Ports `5000` and `8000` belong to the other group's dashboard and ion-loading camera UI |
| **Repository** | [wavemeter-control](https://github.com/MIST-Barium-Cavity-Chamber/wavemeter-control) |

The API reads every channel once per second and keeps a 14-day measurement log
and a drift log. Channels 3 (553 nm), 6 (650 nm) and 7 (493 nm) are ours and
writable; the other group's channels are read-only. Channel 9 is the 1762 nm
light on a separate Bristol 671A-IR wavemeter (USB network link, `10.199.199.1`). It
accepts one connection, which the other group's dashboard holds, so the API
reads channel 9 through that dashboard. The 493 nm wavemeter lock steers the
piezo of DLC pro `10.236.88.113` laser 2. The API replaced the earlier
`wavemeter-api` service on 2026-12-14.

## Lasers

Lasers and current drivers, controlled from the Source Control Pi unless noted.

| Wavelength | Name | Hardware | Address / connection | Wavemeter | Controls |
|---|---|---|---|---|---|
| 493 nm | Ba-138 493 nm | Toptica DLC pro, laser 2 | `10.236.88.113` | ch 7 | current, temperature, piezo, scan |
| 413 nm | 413 nm | Toptica DLC pro, laser 1 | `10.236.88.113` | — | current, temperature, piezo, scan |
| 493 nm | 493 nm reference | Toptica DLC pro, laser 2 | `10.236.88.135` | — | current, temperature, piezo, scan |
| 650 nm | 650 nm reference | Toptica DLC pro, laser 1 | `10.236.88.135` | ch 6 | current, temperature, piezo, scan |
| 650 nm | Ba-138 650 nm | AOSense | USB serial (adapter not plugged into the Pi on 2026-12-17) | — | current, temperature, piezo |
| 403 nm | Ba-138 403 nm | SRS LDC501 driver | USB serial | — | current |
| 553 nm | Optromix 553 nm | Optromix DSY-553 fiber laser + Arroyo 6305 TEC | Optromix Pi `10.236.88.193` | ch 3 | power, TEC setpoint, lock |
| 614 nm | 614 nm reference | *placeholder* | — | — | — |
| 1762 nm | 1762 nm reference | *placeholder* | — | ch 9 (Bristol 671A-IR) | — |
| 2052 nm | Ba-138 2052 nm | *placeholder* | — | — | — |

Placeholder rows are slots in the source-control configuration that aren't
connected yet.

## Locks

The Source Control Pi manages the locks; the Web Controller's **Sources → Locks**
tab shows them, and engaging or releasing one needs a confirmation.

| Lock | Actuator | Error signal | Runs on |
|---|---|---|---|
| Toptica DLC pro locks (both 493 nm lasers, 650 nm reference) | DLC pro | DLC pro lock module | The DLC pro controllers |
| 493 nm wavemeter lock | DLC pro `10.236.88.113` laser 2 piezo | Wavemeter channel 7 | Wavemeter Control Desktop |
| 553 nm lock | Arroyo TEC setpoint | Wavemeter channel 3 | Optromix 553 Pi |
| Trap RF amplitude | SG382 external AM | Trap pickoff | Red Pitaya (not yet connected to source control) |

## Trap RF chain

The trap RF amplitude is stabilised by a PID loop running on a Red Pitaya with
[PyRPL](https://pyrpl.readthedocs.io/). It is started by hand from a Windows
PC.

```
SG382 → ZHL-5W-1+ amplifier → ZMDC-20-3+ coupler → helical resonator → trap PCB → trap
          coupler tap → 13 dB → Red Pitaya in1 (monitor)
          trap pickoff ──────→ Red Pitaya in2 (error signal)
Red Pitaya out1 → SG382 MOD IN (external AM)
Red Pitaya out2 (10 MHz) → SG382 10 MHz IN
```

The Red Pitaya demodulates the pickoff signal and drives the SG382's external-AM
input to hold the RF amplitude constant. The SG382 driver enforces an amplitude
safety ceiling. This project is in development and not yet on GitHub.

## Networked instruments

| Instrument | Address | Purpose | Driven by |
|---|---|---|---|
| **ARTIQ Kasli core** | `10.236.88.213` | Experiment timing: DDS, DAC, ADC and TTL | ARTIQ Control Desktop |
| **Ion imaging camera** (Point Grey Blackfly GigE) | `10.236.88.154` | Ion and trap imaging | Ablation Control Pi |
| **SG382 Trap RF Source** | `10.236.88.155` | Trap RF signal generator | Source Control Pi (settings), Red Pitaya lock (external AM) |
| **Barium Cavity Toptica DLC pro** | `10.236.88.113` | Ba-138 493 nm and 413 nm lasers | Source Control Pi, wavemeter lock |
| **Reference Toptica DLC pro** | `10.236.88.135` | 493 nm and 650 nm reference lasers | Source Control Pi |
| **RF Lock Red Pitaya** | `10.236.88.136` | Trap RF amplitude lock (PyRPL) | Runs on its own |
| **Moku:Lab** (Liquid Instruments) | `10.236.88.156` | Multi-function test and measurement instrument | — |

## Remote access

Every control computer accepts **SSH with a key**, so all of them can be
managed from the Main Desktop without a monitor or keyboard attached.

1. Create an SSH key on your computer if you don't have one
   (`ssh-keygen -t ed25519`).
2. Ask an admin to add your public key to each machine you need. On the Windows
   wavemeter desktop, an administrator account reads its keys from
   `C:\ProgramData\ssh\administrators_authorized_keys` instead of
   `~\.ssh\authorized_keys`.
3. Add the aliases to your `~/.ssh/config`. The full block is in the
   [infrastructure-manager README](https://github.com/MIST-Barium-Cavity-Chamber/infrastructure-manager#ssh-config).
   Each entry looks like:

   ```
   Host cryo-control
     HostName 10.236.88.159
     User gyeonghun
     IdentityFile ~/.ssh/id_ed25519
     ServerAliveInterval 30
   ```

4. Run the **Infrastructure Manager** page to check that every machine accepts
   your key and its services answer.

Services that listen on loopback only, like the ARTIQ master ports and the
ablation fallback page, are reached through SSH tunnels (`ssh -L`).

## Repositories

| Repository | Host | Runs on |
|---|---|---|
| [BariumCavityWebController](https://github.com/MIST-Barium-Cavity-Chamber/BariumCavityWebController) | GitHub (org) | Main Desktop |
| [infrastructure-manager](https://github.com/MIST-Barium-Cavity-Chamber/infrastructure-manager) | GitHub (org) | Main Desktop |
| [Artiq-Web-Dashboard](https://github.com/MIST-Barium-Cavity/Artiq-Web-Dashboard) | GitHub (MIST-Barium-Cavity org) | ARTIQ Control Desktop |
| [barium-microcavity-artiq](https://github.com/MIST-Barium-Cavity-Chamber/barium-microcavity-artiq) | GitHub (org), mirrored to [GitLab](https://gitlab.com/duke-artiq/system-code/barium-microcavity/barium-microcavity-artiq) | ARTIQ Control Desktop |
| [Cryo-control](https://github.com/MIST-Barium-Cavity-Chamber/Cryo-control) | GitHub (org) | Cryo Control Pi |
| [Source-control](https://github.com/MIST-Barium-Cavity-Chamber/Source-control) | GitHub (org) | Source Control Pi |
| [Ablation-control](https://github.com/MIST-Barium-Cavity-Chamber/Ablation-control) | GitHub (org) | Ablation Control Pi |
| [Optromix-553](https://github.com/MIST-Barium-Cavity-Chamber/Optromix-553) | GitHub (org) | Optromix 553 Pi |
| [wavemeter-control](https://github.com/MIST-Barium-Cavity-Chamber/wavemeter-control) | GitHub (org) | Wavemeter Control Desktop |
| [PCB-library](https://github.com/MIST-Barium-Cavity-Chamber/PCB-library) | GitHub (org) | — (trap and cryogenic chamber PCB designs) |

Not yet on GitHub: the trap RF amplitude lock.

## Working rules

- **Live hardware.** These services control lasers, a cryostat and trap RF.
  Before changing or restarting a service in use, check with whoever is running
  the experiment. Don't submit ARTIQ experiments or apply outputs just to test.
- **Shared machines.** The wavemeter desktop also runs another group's
  projects. Don't stop or restart their services without asking.
- **Long-running sessions.** On the cryo and source Pis the services run inside
  tmux sessions kept alive by systemd. Detach with `Ctrl+B`, `D`; don't exit
  or `Ctrl+C` the process.
- **No secrets in commits.** API keys, tokens, credentials, device serials and
  machine-specific settings belong in local config files outside the
  repositories.
- **Deploying changes.** Editing a local copy doesn't change the lab machines.
  Open an issue or pull request in the relevant repository, and deploy to the
  machine after review. The ARTIQ desktop has no internet access, so its code
  is pushed to it from the Main Desktop.
- **Keep this page current.** When a machine, address, account or service
  changes, update this README and `hosts.json` in infrastructure-manager.
