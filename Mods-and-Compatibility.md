# Mods and Compatibility

> This is the v0.3.0 acceptance matrix. Other versions may work, but have not necessarily received equivalent testing.

| Software or mod | v0.3.0 accepted version/status |
| --- | --- |
| Kerbal Space Program 1 | `1.12.5` |
| Python | `3.14` |
| kRPC KSP mod/server | `0.5.4` |
| Python `krpc` | `0.5.4` |
| Python `websockets` | `16.0` |
| Python `pyserial` | `3.5`, ESP32 setup only |
| MechJeb 2 | `2.14.3.0` |
| KRPC.MechJeb | `0.7.1` |
| WoobiesControlStats | `0.2.1` |
| KRPC.StageStats | `0.2.1` |
| KRPC.SystemHeat | `0.2.0` |
| System Heat | `0.9.1` |
| RemoteTech | Optional; exposed through base kRPC `0.5.4` |
| Notes | Optional; tested with `0.17.0.0` |
| Kerbal Alarm Clock Updated | Optional; tested with `3.14.2.7` |

## Optional integrations

| Integration | What it enables |
| --- | --- |
| MechJeb 2 + KRPC.MechJeb | Editor and Flight atmospheric/vacuum stage analysis; Smart A.S.S status |
| System Heat | Heat-loop generation, rejection, net load, and temperature in kW |
| No System Heat | Automatic stock per-part temperature and heat-flux monitoring in W |
| Near Future Electrical and related producers | Reactor, solar, RTG, alternator, fuel-cell, and other output details |
| RemoteTech | Signal delay through base kRPC |
| Notes | Read-only note browser and pinned Flight note |
| Kerbal Alarm Clock Updated | KAC alarms merged with stock alarms in Mission Control |

Missing optional integrations should not prevent unrelated panels from operating. The live kRPC connection is authoritative; the launcher's GameData scan is an informational preflight.

## Heat source selection

The Heat Management panel chooses its source automatically:

1. If System Heat is installed, registered, and has active-vessel loops, the panel shows System Heat in kilowatts.
2. Otherwise, it falls back to stock thermal values in watts.

The launcher reports whether it found the System Heat plugin, but the live service response determines what the dashboard actually displays.

## Alarm sources

Stock alarms are available through the stock-game extension. KAC support uses KAC's official kRPC bridge plus the `WoobiesControlStats` bootstrap that retries bridge initialization after KAC becomes ready. No Module Manager patch is required.
