# Getting Started

> Applies to Woobie's Mission Control v0.8.0 on Windows.

## Before you start

### Required

| Dependency | Accepted version | Why it is needed |
| --- | --- | --- |
| Kerbal Space Program 1 for Windows | `1.12.5` | The tested game version |
| [Python](https://www.python.org/downloads/windows/) | `3.14` | Runs the package-local dashboard environment |
| [kRPC KSP mod/server](https://github.com/krpc/krpc/releases/tag/v0.6.0) | `0.6.0` | Supplies live game data |
| Internet access | First setup only | Downloads pinned Python packages into the local environment |

Install the standard Windows build of Python 3.14 so the launcher can find it.
Keep the extracted release in a writable folder outside KSP's `GameData`
directory.

[CKAN](https://github.com/KSP-CKAN/CKAN/releases/latest) is the recommended way
to install KSP mods and their dependencies.

### Recommended integrations

The dashboard works without these mods, but each one enables additional data:

| Integration | Accepted version or status | What it enables |
| --- | --- | --- |
| [MechJeb 2](https://github.com/MuMech/MechJeb2) | `2.15.3.0` | Stage simulation, Smart A.S.S status, transfer windows, and maneuver planning |
| [System Heat](https://github.com/KSPModStewards/SystemHeat/releases/tag/0.9.1) | `0.9.1` | Heat-loop and component telemetry plus guarded radiator controls in kW |
| [zer0Kerbal's Notes (Kollege Ruled)](https://github.com/zer0Kerbal/Notes/releases/tag/0.17.0.0-adoption) | `0.17.0.0` | Read-only note browser and pinned Flight note |
| [Kerbal Alarm Clock Updated](https://github.com/linuxgurugamer/KerbalAlarmClock/releases/tag/3.14.2.7) | `3.14.2.7` | KAC alarms beside stock alarms |
| [RemoteTech](https://github.com/RemoteTechnologiesGroup/RemoteTech) | Optional | Signal-delay telemetry when RemoteTech is active |
| [Near Future Electrical](https://github.com/post-kerbin-mining-corporation/NearFutureElectrical) and related producers | Optional | Detailed electrical-generation sources |
| Dynamic Battery Storage | Optional | Preferred VAB/SPH electrical producer and consumer inventory, with stock fallback |
| [Near Future Solar](https://github.com/post-kerbin-mining-corporation/NearFutureSolar) | Optional | Curved-panel generation and exposure telemetry |
| [Far Future Technologies](https://github.com/post-kerbin-mining-corporation/FarFutureTechnologies) | Optional | Fusion reactor telemetry, fuel life, startup charge, and native controls |

Without System Heat, Heat Management falls back to stock per-part thermal
telemetry. Missing optional integrations do not prevent unrelated panels from
working.

Mission Control v0.8.0 supplies its own `KRPC.WoobiesMechJeb` bridge. Do not
install the older upstream `GameData\kRPC\KRPC.MechJeb.dll` beside it; the
launcher backs up and removes that superseded copy during service repair.

See [Mods and Compatibility](Mods-and-Compatibility) for the full accepted
matrix and fallback behavior.

## What the package installs

You need to install Python itself, but you should not manually install the
dashboard's Python packages. First-run setup creates a package-local `.venv`
and installs only the dependencies for the selected components:

| Selected component | Installed automatically in `.venv` |
| --- | --- |
| Mission Control Dashboard | Python `krpc` `0.6.0`, `protobuf` `7.35.1`, and `websockets` `16.0` |
| ESP32 Controlpad | Python `krpc` `0.6.0`, `protobuf` `7.35.1`, and `pyserial` `3.5` |

The release also includes the compiled dashboard and four Mission Control kRPC
services:

- WoobiesControlStats `0.2.21`;
- KRPC.StageStats `0.2.10`;
- KRPC.SystemHeat `0.2.11`;
- KRPC.WoobiesMechJeb `0.8.10`.

Use the launcher's **Install / Repair** action to place or repair these services
in `GameData`. Node.js, Vite, pnpm, and React source are development tools and
are not required by an end user.

## Install

1. [Download the v0.8.0 ZIP](https://github.com/SacredWoobie/woobies-mission-control/releases/download/v0.8.0/Woobies-Mission-Control-v0.8.0.zip).
2. Extract the complete archive into a writable folder outside KSP's
   `GameData`. Keep the top-level `Dashboard` and `GameData` folders together.
3. Open `Dashboard` and run `Start KSP Dashboard.bat`.
4. Choose Dashboard + ESP32, Dashboard only, ESP32 only, or Exit. See
   [Installation Options](Installation-Options).
5. Select the main KSP installation folder—the folder that contains
   `GameData`, not `GameData` itself.
6. With KSP closed, review **Mission Control KSP services** and use
   **Install / Repair** when requested.
7. Start KSP, load a save, and enter Space Center, Tracking Station, the
   VAB/SPH, or Flight. The main menu is not sufficient because kRPC stops its
   servers while no save is loaded.
8. Confirm kRPC is running, choose **Test connection**, then start
   **Dashboard feed (telemetry + React)**. With LAN access off, the launcher
   opens the local dashboard automatically.

Eligible updater-capable packages can install v0.8.0 through **Check now** and
**Review & install**. Version 0.6.0 and older packages, source checkouts, and
packages without a valid managed-install manifest must use the complete v0.8.0
ZIP. See [Upgrading to v0.8.0](Upgrading-to-v0.8.0).

## Expected addresses

| Purpose | Address or port |
| --- | --- |
| kRPC address | `127.0.0.1` |
| kRPC RPC port | `50000` |
| kRPC stream port | `50001` |
| Mission Control dashboard and telemetry | `http://127.0.0.1:8090/` |
| Optional trusted-LAN dashboard | The private IPv4 URL shown by the launcher |

Port `8090` belongs to Mission Control. Do not use it as kRPC's RPC or stream
port.

## Optional trusted-LAN access

Leave **Allow local network access** off unless every device on the selected
network is trusted. When enabling it:

1. choose an active private IPv4 address from the LAN address list;
2. read the **Enable trusted-LAN dashboard access?** warning;
3. choose **Enable LAN access**, leaving **Remember that I understand this
   warning** unchecked if you want the warning on every enable action;
4. start the feed again and use **Copy LAN URL** for the trusted device.

LAN access has no authentication or encryption and gives trusted peers the
same data and command access as the local dashboard. If Windows prompts, allow
access on **Private networks only**. Mission Control does not create firewall
rules. Never forward port `8090` through a router or expose it to a public or
untrusted network.

Changing LAN enablement or the selected address stops a running feed. While LAN
access is enabled, **Start** does not open a browser on the host; use **Open
dashboard** when you also want the local loopback view.

## Confirm the installation

A healthy first launch should show:

- a green Dashboard component status in the launcher;
- **Test connection** reporting a responding kRPC server;
- all four installed Mission Control services reporting current;
- the dashboard view that matches the current KSP scene;
- `PLANS · SHARED FILE` in the dashboard footer after planner storage connects.

If the browser opens but remains offline or linking, continue with
[Troubleshooting](Troubleshooting).

Use the launcher's Stop button to stop the Dashboard feed. Closing only the
browser tab does not stop the local telemetry process.
