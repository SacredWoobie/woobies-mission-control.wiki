# Upgrading to v0.4.1

Version 0.4.1 improves VAB/SPH staging recalculation. It retains the last
confirmed same-craft values while MechJeb works, accepts zero-delta-v terminal
stages such as a final decoupler, and publishes completed body, altitude, and
Mach changes sooner.

## Upgrade

1. Download and extract the complete v0.4.1 package into a fresh writable
   folder outside KSP's `GameData`.
2. Close KSP.
3. Run `Dashboard\Start KSP Dashboard.bat`.
4. Select the KSP folder that contains `GameData`.
5. Use **Install / Repair** and confirm `KRPC.StageStats 0.2.7` is installed.
6. Restart KSP, load a save, and start the Dashboard feed.

Keep the package's `Dashboard` and `GameData` folders together. Do not copy the
dashboard itself into KSP's `GameData`.

## v0.4.1 service set

| Service | Version |
| --- | --- |
| WoobiesControlStats | `0.2.1` |
| KRPC.StageStats | `0.2.7` |
| KRPC.SystemHeat | `0.2.2` |
| KRPC.WoobiesMechJeb | `0.8.6` |

The launcher backs up replaced Mission Control DLLs before installing the
packaged set.

## Plans and settings

Existing saved mission plans, launcher settings, panel state, and Notes/KAC
configuration remain compatible. Version 0.4.1 does not require clearing
browser storage or recreating plans.

## Roll back

Close KSP and use the complete v0.4.0 package's launcher to reinstall its exact
service set. Keep the automatic DLL backups until the rollback has been
accepted in KSP.
