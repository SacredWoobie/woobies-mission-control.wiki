# Getting Started

> Applies to Woobie's Mission Control v0.3.0 on Windows.

## Before you start

### Required for the dashboard

Install or confirm these before running `Start KSP Dashboard.bat`:

| Dependency | v0.3.0 known-good version | Why it is needed |
| --- | --- | --- |
| Kerbal Space Program 1 for Windows | `1.12.5` | The accepted game version |
| [Python](https://www.python.org/downloads/windows/) | `3.14` | Creates and runs the package-local dashboard environment |
| [kRPC KSP mod/server](https://github.com/krpc/krpc/releases/tag/v0.5.4) | `0.5.4` | Supplies all live game data |
| Internet access | First setup only | Downloads the pinned Python packages into the local environment |

Install the standard Windows build of Python 3.14 so the launcher can find it.
Keep the extracted release in a writable folder outside KSP's `GameData`
directory.

For KSP mods, [CKAN](https://github.com/KSP-CKAN/CKAN/releases/latest) is the
recommended installation route and handles the normal `GameData` placement and
dependencies. Use it to select the tested versions shown below. The linked
GitHub projects are the upstream source and manual-download reference.

### Recommended for full functionality

The dashboard can start without the following mods. Install the integrations
you want before launching KSP if you want their panels and data available on
the first connection:

| Mod or integration | v0.3.0 tested version | What it enables |
| --- | --- | --- |
| [MechJeb 2](https://github.com/MuMech/MechJeb2) + KRPC.MechJeb from [kRPC](https://github.com/krpc/krpc/releases/tag/v0.5.4) | `2.14.3.0` + `0.7.1` | Atmospheric/vacuum staging analysis and Smart A.S.S status |
| [System Heat](https://github.com/KSPModStewards/SystemHeat/releases/tag/0.9.1) | `0.9.1` | System Heat loop generation, rejection, net load, and temperature in kW |
| [Notes](https://github.com/zer0Kerbal/Notes/releases/tag/0.17.0.0-adoption) | `0.17.0.0` | Read-only note browser and pinned Flight note |
| [Kerbal Alarm Clock Updated](https://github.com/linuxgurugamer/KerbalAlarmClock/releases/tag/3.14.2.7) | `3.14.2.7` | KAC alarms alongside stock alarms in Mission Control |
| [RemoteTech](https://github.com/RemoteTechnologiesGroup/RemoteTech) | Optional; supported through kRPC `0.5.4` | Signal-delay telemetry |
| [Near Future Electrical](https://github.com/post-kerbin-mining-corporation/NearFutureElectrical) and related producers | Optional | Detailed reactor, solar, RTG, alternator, and fuel-cell output |

Without System Heat, the Heat Management panel automatically falls back to
stock per-part thermal data. Missing optional integrations do not prevent
unrelated dashboard panels from working.

MechJeb requires the following pair:

- MechJeb 2 `2.14.3.0`;
- KRPC.MechJeb `0.7.1`, included with the complete kRPC `0.5.4` package.

> **MechJeb `2.14.3.0` is intentionally the older, known-good version for
> Mission Control v0.3.0.** Newer MechJeb releases may work, but have not been
> validated with this dashboard/service combination. The launcher reports them
> as untested and recommends selecting `2.14.3.0` in CKAN for known-good
> compatibility.

See [Mods and Compatibility](Mods-and-Compatibility) for the complete acceptance
matrix and fallback behavior.

### Installed or provided by Mission Control

You need to install **Python itself**, but you should not manually install the
dashboard's Python packages. First-run setup creates a package-local `.venv`
and installs only the dependencies for the components you select:

| Selected component | Installed automatically in `.venv` |
| --- | --- |
| Mission Control Dashboard | Python `krpc` `0.5.4` and `websockets` `16.0` |
| ESP32 Controlpad | Python `krpc` `0.5.4` and `pyserial` `3.5` |

This does not add, upgrade, or remove packages in your system Python
environment. Selecting both components installs the combined set; a skipped
component can be set up later from the launcher.

The complete release also includes the compiled React dashboard and these
Mission Control kRPC services:

- WoobiesControlStats `0.2.1`;
- KRPC.StageStats `0.2.1`;
- KRPC.SystemHeat `0.2.0`.

Do not download those services separately. After selecting your KSP folder,
use the launcher's **Install / Repair** action to place or repair them in
`GameData`. Node.js, Vite, pnpm, and React source are development tools and are
not required by an end user.

## Install

1. [Download the v0.3.0 ZIP](https://github.com/SacredWoobie/woobies-mission-control/releases/download/v0.3.0/Woobies-Mission-Control-v0.3.0.zip).
2. Extract the complete archive. Keep the top-level `Dashboard` and `GameData` folders together.
3. Open the extracted `Dashboard` folder and run `Start KSP Dashboard.bat`.
4. On first run, choose Dashboard + ESP32, Dashboard only, ESP32 only, or Exit. See [Installation Options](Installation-Options).
5. In the launcher, choose the main KSP installation folder: the folder that **contains** `GameData`, not `GameData` itself.
6. With KSP closed, review **Mission Control KSP services**. Use **Install / Repair** if a packaged service is missing, outdated, mismatched, or damaged.
7. Start KSP, load a save, and enter Space Center, Tracking Station, the VAB/SPH, or Flight. The main menu is not sufficient because kRPC does not keep its servers active there.
8. Confirm kRPC is running, then choose **Test connection** in the launcher.
9. Start **Dashboard feed (telemetry + React)**. The launcher waits for the loopback server and opens the dashboard automatically.

## Expected addresses

| Purpose | Address or port |
| --- | --- |
| kRPC address | `127.0.0.1` |
| kRPC RPC port | `50000` |
| kRPC stream port | `50001` |
| Mission Control dashboard and telemetry | `http://127.0.0.1:8090/` |

Port `8090` belongs to Mission Control. Do not change kRPC's RPC or stream port to `8090`.

## Confirm the installation

A healthy first launch should show:

- a green Dashboard component status in the launcher;
- **Test connection** reporting a responding kRPC server;
- all three installed Mission Control services reporting current;
- the correct dashboard view for the current KSP scene;
- a connected Datalink tab, normally collapsed at the top of the left rail.

If the browser opens but remains offline or linking, continue with [Troubleshooting](Troubleshooting).

## Stop and restart

Use the launcher's Stop button to stop the Dashboard feed. Closing only the browser tab does not stop the local telemetry process. You can leave the launcher open while moving between KSP scenes; the dashboard changes views automatically.
