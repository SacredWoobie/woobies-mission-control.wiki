# Mods and Compatibility

> This is the v0.8.0 acceptance matrix. Other versions may work, but have not
> necessarily received equivalent testing.

## Required setup

The minimum live-dashboard setup is KSP `1.12.5`,
[Python `3.14`](https://www.python.org/downloads/windows/), and the
[kRPC KSP mod/server `0.6.0`](https://github.com/krpc/krpc/releases/tag/v0.6.0).
First-run setup also needs internet access.

The launcher creates an isolated Python environment and installs Python `krpc`
`0.6.0`, `protobuf` `7.35.1`, and `websockets` `16.0`; `pyserial` `3.5` is
added only when the ESP32 component is selected.

Use [CKAN](https://github.com/KSP-CKAN/CKAN/releases/latest) as the preferred
way to install KSP mods and their dependencies.

## Accepted versions

| Software or mod | v0.8.0 accepted version/status |
| --- | --- |
| Kerbal Space Program 1 | `1.12.5` |
| [Python](https://www.python.org/downloads/windows/) | `3.14` |
| [kRPC KSP mod/server](https://github.com/krpc/krpc/releases/tag/v0.6.0) | `0.6.0` |
| Python `krpc` | `0.6.0` |
| Python `protobuf` | `7.35.1` |
| Python `websockets` | `16.0` |
| Python `pyserial` | `3.5`, ESP32 setup only |
| [MechJeb 2](https://github.com/MuMech/MechJeb2) | `2.15.3.0` |
| WoobiesControlStats | `0.2.21` |
| KRPC.StageStats | `0.2.10` |
| KRPC.SystemHeat | `0.2.11` |
| KRPC.WoobiesMechJeb | `0.8.10` |
| [System Heat](https://github.com/KSPModStewards/SystemHeat/releases/tag/0.9.1) | `0.9.1` |
| Dynamic Battery Storage | Optional; preferred Editor electrical model with stock fallback |
| [RemoteTech](https://github.com/RemoteTechnologiesGroup/RemoteTech) | Optional; exposed through kRPC `0.6.0` |
| [zer0Kerbal's Notes (Kollege Ruled)](https://github.com/zer0Kerbal/Notes/releases/tag/0.17.0.0-adoption) | Optional; tested with `0.17.0.0` |
| [Kerbal Alarm Clock Updated](https://github.com/linuxgurugamer/KerbalAlarmClock/releases/tag/3.14.2.7) | Optional; tested with `3.14.2.7` |
| [Near Future Solar](https://github.com/post-kerbin-mining-corporation/NearFutureSolar) | Optional; curved arrays using `ModuleCurvedSolarPanel` are supported |
| [Far Future Technologies](https://github.com/post-kerbin-mining-corporation/FarFutureTechnologies) | Optional; fusion reactor telemetry, shared-fuel life, startup charge, and controls |

`KRPC.WoobiesMechJeb` is included with Mission Control. It replaces the older
upstream `KRPC.MechJeb.dll` and targets MechJeb 2 `2.15.3.0`. Do not install
both bridges. The launcher reports other MechJeb versions as untested rather
than assuming they are broken.

## Optional integrations

| Integration | What it enables |
| --- | --- |
| MechJeb 2 + KRPC.WoobiesMechJeb | Stage analysis, Smart A.S.S status, transfer windows, porkchop plots, and maneuver preview |
| Dynamic Battery Storage | VAB/SPH electrical producer and consumer inventories, battery endurance, and scenario planning; stock modules remain the fallback |
| System Heat | Heat-loop generation, rejection, net load, components, temperature, and guarded radiator controls in kW |
| No System Heat | Automatic stock per-part temperature and heat-flux monitoring in W |
| [Near Future Electrical](https://github.com/post-kerbin-mining-corporation/NearFutureElectrical) and related producers | Reactor, RTG, alternator, fuel-cell, and related output details |
| Near Future Solar and other `ModuleCurvedSolarPanel` parts | Curved-panel generation and solar exposure alongside stock panels |
| Far Future Technologies | Fusion output, throttle, temperature, limiting-fuel life, startup charge, and native controls |
| RemoteTech | Signal delay when RemoteTech is the active communications provider |
| zer0Kerbal's Notes (Kollege Ruled) | Read-only note browser and pinned Flight note |
| Kerbal Alarm Clock Updated | KAC alarms merged with stock alarms |

Missing optional integrations should not prevent unrelated panels from
operating. The live kRPC response is authoritative; the launcher's `GameData`
scan is an informational preflight.

## Planet packs

Mission Control builds its planning catalog from the running game rather than a
stock-only list. Stock and Outer Planets Mod body-catalog coverage from v0.4.0
remains applicable to v0.8.0. Other correctly installed packs should appear
automatically, but may not have received the same route-by-route testing.

## Heat and alarm fallbacks

Heat Management uses System Heat when the registered service reports active
loops. Otherwise it falls back to stock thermal telemetry.

Stock alarms are supplied by WoobiesControlStats. KAC support uses KAC's
official kRPC bridge plus a scene-safe bootstrap that waits for the KAC API to
become ready. No Module Manager patch is required.
