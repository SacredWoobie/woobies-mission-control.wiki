# Upgrading to v0.4.2

Version 0.4.2 expands the Space Center and Tracking Station overview with
collision-safe vessel selection, guarded switching, name and craft-type edits,
stock recovery, confirmed termination with crew-loss warnings, and automatic
population of an empty transfer-window board.

## Upgrade

1. Download and extract the complete v0.4.2 package into a fresh writable
   folder outside KSP's `GameData`.
2. Close KSP.
3. Run `Dashboard\Start KSP Dashboard.bat`.
4. Select the KSP folder that contains `GameData`.
5. Use **Install / Repair** and confirm `WoobiesControlStats 0.2.3` and the
   other packaged services are installed.
6. Restart KSP, load a save, and start the Dashboard feed.

Keep the package's `Dashboard` and `GameData` folders together. Do not copy the
dashboard itself into KSP's `GameData`.

## v0.4.2 service set

| Service | Version |
| --- | --- |
| WoobiesControlStats | `0.2.3` |
| KRPC.StageStats | `0.2.7` |
| KRPC.SystemHeat | `0.2.2` |
| KRPC.WoobiesMechJeb | `0.8.6` |

WoobiesControlStats 0.2.3 supplies the guarded termination service. Recovery
uses KSP's stock path. The launcher backs up replaced Mission Control DLLs
before installing the packaged set.

## Plans and settings

Existing mission plans, launcher settings, panel state, Notes/KAC configuration,
and planner storage remain compatible. Version 0.4.2 does not require clearing
browser storage or recreating plans.

## First checks after upgrading

- Open Space Center or Tracking Station and select two same-named vessels one
  at a time to confirm their detail remains distinct.
- Open **Edit Vessel** and confirm the current name and Tracking Station type.
- Use a disposable uncrewed craft before accepting a termination workflow.
- Confirm a crewed craft lists every aboard Kerbal in the warning and cancel
  without terminating it.

## Roll back

Close KSP and use the complete v0.4.1 package's launcher to reinstall its exact
service set. Keep the automatic DLL backups until the rollback has been
accepted in KSP.
