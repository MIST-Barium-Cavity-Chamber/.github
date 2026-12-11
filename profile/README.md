# MIST Barium Cavity

Control, monitoring and experiment software for a **trapped barium-ion
microcavity experiment** at Duke University.

The experiment combines a cryogenic vacuum system, an RF ion trap, ablation
loading, a set of diode lasers read out on a wavemeter, and an
[ARTIQ](https://m-labs.hk/experiment-control/artiq/) control system. The work is
split across six computers and several networked instruments. Each machine runs
its own service, and a web console on the Main Desktop brings them together for
day-to-day operation.

**Contents:**
[Overview](#system-overview) ·
[Network map](#network-map) ·
[Control computers](#control-computers) ·
[Lasers](#lasers) ·
[Trap RF](#trap-rf-chain) ·
[Instruments](#networked-instruments) ·
[Remote access](#remote-access) ·
[Repositories](#repositories) ·
[Working rules](#working-rules)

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

    subgraph instruments["Networked instruments"]
        cam["Ion imaging camera<br/>.154"]
        moku["Moku:Lab<br/>.156"]
        rp["RF lock Red Pitaya<br/>.136"]
        sg["SG382 trap RF source<br/>.155"]
        t493["Cavity 493 Toptica<br/>.113"]
        tref["Reference 493/650 Toptica<br/>.135"]
    end

    main -- "ARTIQ API :8001" --> artiq
    main -- "cryo API :8000" --> cryo
    main -- "ablation API :8157 (key)" --> ablation
    ablation --> cam
    source --> t493
    source --> tref
    rp -- "PID → external AM" --> sg
```

All addresses are on the lab network `10.236.88.0/24`. The diagram shows only
the last octet.

## Network map

A quick reference for every address in the experiment.

| Address | Name | Kind | SSH alias | Account |
|---|---|---|---|---|
| `10.236.88.113` | Barium Cavity 493 Toptica | Laser controller | — | — |
| `10.236.88.135` | Reference 493/650 Toptica | Laser controller | — | — |
| `10.236.88.136` | RF Lock Red Pitaya | FPGA board | — | — |
| `10.236.88.139` | Wavemeter Control Desktop | Windows PC | `wavemeter-control` | `rayqu` |
| `10.236.88.154` | Ion imaging camera | GigE camera | — | — |
| `10.236.88.155` | SG382 Trap RF Source | Signal generator | — | — |
| `10.236.88.156` | Moku:Lab | Multi-function instrument | — | — |
| `10.236.88.157` | Source Control Raspberry Pi | Debian 13 (arm64) | `source-control` | `gyeonghun` |
| `10.236.88.158` | ARTIQ Control Desktop | Ubuntu 22.04 (x86_64) | `artiq-control` | `gyeonghun-artiq` |
| `10.236.88.159` | Cryo Control Raspberry Pi | Debian 13 (arm64) | `cryo-control` | `gyeonghun` |
| `10.236.88.192` | Ablation Control Raspberry Pi | Debian 13 (arm64) | `ablation-control` | `gyeonghun` |

The SSH aliases are the names used in
[infrastructure-manager](https://github.com/MIST-Barium-Cavity-Chamber/infrastructure-manager);
see [Remote access](#remote-access).

## Control computers

### 1. Main Desktop

The operator console. Nobody needs to sit at the other machines for routine
work.

- **Web controller** (local, port `8787`): one browser UI with Monitoring,
  Control, Events and Configuration pages for the cryostat, an Ablation loading
  workspace, and ARTIQ pages for experiments, hardware, presets, the schedule,
  run history, results and logs. It relays requests to the cryo API, the ARTIQ
  dashboard backend and the ablation service. A supervisor restarts it if it
  exits, and it starts automatically at Windows login. *(Not yet on GitHub.)*
- **Infrastructure Manager** (local, port `8790`): a page that tests SSH login
  and service ports on every lab machine.
  Repository: [infrastructure-manager](https://github.com/MIST-Barium-Cavity-Chamber/infrastructure-manager).

### 2. ARTIQ Control Desktop — `10.236.88.158`

Runs the experiment sequencer and its web dashboard.

| | |
|---|---|
| **Account / alias** | `gyeonghun-artiq` · `ssh artiq-control` |
| **OS** | Ubuntu 22.04, x86_64 |
| **Services** | `artiq-master`, `artiq-web-backend`, `artiq-web-frontend` (systemd **user** services; check with `systemctl --user status`) |
| **Ports on the LAN** | `8001` dashboard backend, `5173` dashboard frontend |
| **Loopback only** | ARTIQ master ports `1066`, `1067`, `3250`, `3251` |
| **Environment** | Nix flake dev shell (`nix develop`); don't run the dashboard from a conda environment |
| **Repositories** | [Artiq-Web-Dashboard](https://github.com/MIST-Barium-Cavity-Chamber/Artiq-Web-Dashboard), [barium-microcavity-artiq](https://gitlab.com/duke-artiq/system-code/barium-microcavity/barium-microcavity-artiq) *(GitLab)* |

The dashboard covers the experiment library and pinned experiment versions,
argument editing, submit and stop, TTL / Urukul / Zotino hardware settings, AOM
presets, the run queue, HDF5 result previews and downloads, logs, live plots,
and a browser source editor. Every real submission is recorded with its code
version, source hash and arguments, and linked to its RID and result file.

### 3. Cryo Control Raspberry Pi — `10.236.88.159`

Controls and monitors the cryostat.

| | |
|---|---|
| **Account / alias** | `gyeonghun` · `ssh cryo-control` |
| **OS** | Debian 13, arm64 |
| **How it runs** | User service `cryo-tmux.service` keeps the tmux session `cryo` alive |
| **Ports on the LAN** | `8000` cryo API, `5900` VNC (wayvnc) |
| **Repository** | [cryo-control-RPi](https://github.com/GyeonghunKim/cryo-control-RPi) |

Hardware: Lakeshore 336 temperature controller (temperatures, heater output and
setpoints), vacuum gauges, the compressor and cold head, the scroll pump, and
safety interlocks. Readings are logged to rotating CSV files.

To watch the live process, run `ssh -t cryo-control tmux attach -t cryo` and
detach with `Ctrl+B`, `D`. **Don't press `Ctrl+C` in that session**: it stops
the cryo process.

### 4. Source Control Raspberry Pi — `10.236.88.157`

Controls the lasers and RF sources. See [Lasers](#lasers) for the full list.

| | |
|---|---|
| **Account / alias** | `gyeonghun` · `ssh source-control` |
| **OS** | Debian 13, arm64 |
| **How it runs** | System service `ba-cavity-source-control.service`, a watchdog that keeps the tmux session `ba-cavity-source-control` running. The app is Flask served by Gunicorn. |
| **Ports on the LAN** | `5000` web UI and REST API |
| **API** | `http://10.236.88.157:5000/api/v1`, documented at `/api/docs`; Python client `BariumCavityClient` |
| **Repository** | [ba-cavity-source-control](https://github.com/GyeonghunKim/ba-cavity-source-control) |

RF and signal sources on this Pi: an SRS SG382 (RF output, frequency, power), a
LabBrick LMS-602D (frequency, power, RF output, PLL lock), and a Rigol DG4102
function generator (shape, frequency, offset, amplitude).

### 5. Ablation Control Raspberry Pi — `10.236.88.192`

Loads ions by laser ablation and shows the cameras used for it.

| | |
|---|---|
| **Account / alias** | `gyeonghun` · `ssh ablation-control` |
| **OS** | Debian 13, arm64 |
| **How it runs** | User service `ablation-loading.service` |
| **Ports on the LAN** | `8157` web UI and API. LAN requests need the shared API key (`X-Ablation-Key` header); without it the Pi answers 403. |
| **Repository** | [Ablation-control](https://github.com/MIST-Barium-Cavity-Chamber/Ablation-control) |

Controls the Falcon 157 ablation laser (connection, pulse mode, time limits,
Q-switch, current) and streams two cameras:

- **Ion / trap imaging:** Point Grey Blackfly GigE camera at `10.236.88.154`,
  1920 × 1200 monochrome, with exposure, gain and frame-rate control.
- **Target alignment:** Thorlabs DCx C1285R12M, 1280 × 1024 monochrome.

Neither the laser nor the cameras start automatically when the service starts.

The Main Desktop web controller reaches this API over the LAN with the shared
key. It reads the key from `~/.config/ablation-loading/api-key`, which is kept
out of git and out of synced folders. To open the Pi's own UI from another
machine without the key, tunnel its loopback port:
`ssh -N -L 127.0.0.1:8157:127.0.0.1:8157 ablation-control`, then browse to
`http://127.0.0.1:8157/`.

### 6. Wavemeter Control Desktop — `10.236.88.139`

Reads out the HighFinesse wavemeter. **This machine is shared with other lab
members.**

| | |
|---|---|
| **Account / alias** | `rayqu` · `ssh wavemeter-control` |
| **OS** | Windows (OpenSSH server) |
| **How it runs** | Scheduled tasks: `WavemeterHighFinesseAtLogon` starts the HighFinesse software at login, and `WavemeterAPI8010Hidden` runs the wavemeter API in the background. The API's watchdog task is currently disabled. |
| **Ports on the LAN** | `8010` wavemeter API, `5000` wavemeter dashboard, `8000` ion-loading camera UI |
| **Repositories** | [wavemeter-dashboard-hj](https://github.com/honggij/wavemeter-dashboard-hj), [hj-ion-loading-webui](https://github.com/honggij/hj-ion-loading-webui) |

## Lasers

Lasers and current drivers controlled from the Source Control Pi.

| Wavelength | Name | Hardware | Address / connection | Controls |
|---|---|---|---|---|
| 493 nm | Ba-138 493 nm | Toptica, laser 2 | `10.236.88.113` | current, temperature, piezo, scan |
| 493 nm | 493 nm reference | Toptica, laser 2 | `10.236.88.135` | current, temperature, piezo, scan |
| 650 nm | 650 nm reference | Toptica, laser 1 | `10.236.88.135` | current, temperature, piezo, scan |
| 650 nm | Ba-138 650 nm | AOSense | USB serial | current, temperature, piezo |
| 403 nm | Ba-138 403 nm | SRS LDC501 driver | — | current |
| 553 nm | 553 nm reference | *placeholder* | — | — |
| 614 nm | 614 nm reference | *placeholder* | — | — |
| 1762 nm | 1762 nm reference | *placeholder* | — | — |
| 2052 nm | Ba-138 2052 nm | *placeholder* | — | — |

Placeholder rows are slots in the source-control configuration that aren't
connected yet.

## Trap RF chain

The trap RF amplitude is stabilised by a PID loop running on a Red Pitaya with
[PyRPL](https://pyrpl.readthedocs.io/).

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
| **Ion imaging camera** (Point Grey Blackfly GigE) | `10.236.88.154` | Ion and trap imaging | Ablation Control Pi |
| **Moku:Lab** (Liquid Instruments) | `10.236.88.156` | Multi-function test and measurement instrument | — |
| **RF Lock Red Pitaya** | `10.236.88.136` | Trap RF amplitude lock (PyRPL) | Runs on its own |
| **SG382 Trap RF Source** | `10.236.88.155` | Trap RF signal generator | Red Pitaya lock (external AM) |
| **Barium Cavity 493 Toptica** | `10.236.88.113` | Ba-138 493 nm laser | Source Control Pi |
| **Reference 493/650 Toptica** | `10.236.88.135` | 493 nm and 650 nm reference lasers | Source Control Pi |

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

Services that listen on loopback only, like the ARTIQ master ports, are reached
through SSH tunnels (`ssh -L`). The same works for the ablation UI when you
don't have its API key.

## Repositories

| Repository | Host | Runs on |
|---|---|---|
| [infrastructure-manager](https://github.com/MIST-Barium-Cavity-Chamber/infrastructure-manager) | GitHub (org) | Main Desktop |
| [Artiq-Web-Dashboard](https://github.com/MIST-Barium-Cavity-Chamber/Artiq-Web-Dashboard) | GitHub (org) | ARTIQ Control Desktop |
| [barium-microcavity-artiq](https://gitlab.com/duke-artiq/system-code/barium-microcavity/barium-microcavity-artiq) | GitLab (duke-artiq) | ARTIQ Control Desktop |
| [Ablation-control](https://github.com/MIST-Barium-Cavity-Chamber/Ablation-control) | GitHub (org) | Ablation Control Pi |
| [cryo-control-RPi](https://github.com/GyeonghunKim/cryo-control-RPi) | GitHub (personal) | Cryo Control Pi |
| [ba-cavity-source-control](https://github.com/GyeonghunKim/ba-cavity-source-control) | GitHub (personal) | Source Control Pi |
| [wavemeter-dashboard-hj](https://github.com/honggij/wavemeter-dashboard-hj) | GitHub (personal) | Wavemeter Control Desktop |
| [hj-ion-loading-webui](https://github.com/honggij/hj-ion-loading-webui) | GitHub (personal) | Wavemeter Control Desktop |

Not yet on GitHub: the Main Desktop web controller and the trap RF amplitude
lock.

## Working rules

- **Live hardware.** These services control lasers, a cryostat and trap RF.
  Before changing or restarting a service in use, check with whoever is running
  the experiment.
- **Shared machines.** The wavemeter desktop also runs other lab members'
  projects. Don't stop or restart their services without asking.
- **Long-running sessions.** On the cryo and source Pis the services run inside
  tmux sessions kept alive by systemd. Detach with `Ctrl+B`, `D`; don't exit
  or `Ctrl+C` the process.
- **No secrets in commits.** Device serials, credentials and machine-specific
  settings belong in local config files.
- **Deploying changes.** Editing a local copy doesn't change the lab machines.
  Open an issue or pull request in the relevant repository, and deploy to the
  machine after review.
- **Keep this page current.** When a machine, address, account or service
  changes, update this README and `hosts.json` in infrastructure-manager.
