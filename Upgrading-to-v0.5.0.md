# Upgrading to v0.5.0

Version 0.5.0 redesigns the Mission Control, VAB/SPH, and Flight dashboards
without changing the four packaged kRPC service versions from v0.4.4.

## Upgrade

1. Download and extract the complete v0.5.0 package into a fresh writable
   folder outside KSP's `GameData`.
2. Close KSP.
3. Run `Dashboard\Start KSP Dashboard.bat` from the new package.
4. Select the KSP folder that contains `GameData`.
5. Confirm all four Mission Control services report current. Use
   **Install / Repair** only if requested.
6. Restart KSP, load a save, and start the Dashboard feed.

Keep the package's `Dashboard` and `GameData` folders together. Existing
mission plans, launcher settings, Notes/KAC configuration, and shared planner
storage remain compatible. Older hidden-Flight preferences migrate into the
new Monitor or Plan workspace instead of leaving those panels inaccessible.

## What changed

- Flight now has persistent vessel state beside **MONITOR** and **PLAN**
  workspaces, a projected spherical navball, and software Master Caution.
- Mission Control groups the fleet through the live solar hierarchy and adds
  richer vessel, roster, alarm, and Active Contracts briefings.
- VAB/SPH combines craft totals, staging, and resources in one dense analysis
  view beside compact assigned-plan cards.
- Telemetry-integrity changes distinguish unavailable, incomplete, and
  not-applicable state and correct thrust display for mod-controlled engines.
- Keyboard focus, Escape handling, internal scrolling, portrait layout, and
  short-landscape behavior have been tightened across the redesigned scenes.

## v0.5.0 service set

| Service | Version |
| --- | --- |
| WoobiesControlStats | `0.2.6` |
| KRPC.StageStats | `0.2.7` |
| KRPC.SystemHeat | `0.2.9` |
| KRPC.WoobiesMechJeb | `0.8.6` |

These are the same service versions shipped with v0.4.4. No DLL replacement is
needed when the launcher already reports all four services as current.

## First checks after upgrading

- Confirm Mission Control shows fleet groups, roster totals, bounded alarms,
  and the focused contract reader.
- In the VAB/SPH, edit reference body, altitude, or Mach and confirm staging
  recalculates for the current craft.
- In Flight, switch between Monitor and Plan and confirm persistent Ascension,
  Consumables, and Staging remain visible.
- If an engine mod controls thrust independently of stock throttle, confirm the
  dashboard reports active thrust rather than zero.

## Roll back

Close KSP and use the complete v0.4.4 package's launcher. The service set is
unchanged, so rollback affects the launcher and dashboard files. Shared planner
and Notes data remain under `%LOCALAPPDATA%\WoobiesMissionControl`; keep those
files if you need to return to v0.5.0 later.
