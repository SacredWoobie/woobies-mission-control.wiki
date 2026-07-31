# Upgrading to v0.3.0

> Historical guide for the v0.3.0 release. Current users should follow
> [Upgrading to v0.4.2](Upgrading-to-v0.4.2).

v0.3.0 replaces the legacy HTML dashboard with the compiled React dashboard and changes the stock-game extension layout. Treat it as a fresh extracted package rather than copying new files over an older Dashboard folder.

## Recommended upgrade

1. Stop the old Dashboard feed and ESP32 bridge.
2. Close KSP before changing DLLs.
3. Extract v0.3.0 into a new folder outside `GameData`.
4. Run the new `Dashboard\Start KSP Dashboard.bat` and choose the components you use.
5. Select the same main KSP installation folder.
6. Use **Install / Repair** to install the v0.3.0 service set.
7. Start KSP, load a save, run **Test connection**, and start the Dashboard feed.
8. After acceptance, archive or delete the old extracted Dashboard folder. Previous releases remain available on GitHub if you need to roll back.

## Service changes

v0.3.0 installs exactly these services:

| Service | Version |
| --- | --- |
| `WoobiesControlStats/WoobiesControlStats.dll` | `0.2.1.0` |
| `KRPC.StageStats/KRPC.StageStats.dll` | `0.2.1.0` |
| `KRPC.SystemHeat/KRPC.SystemHeat.dll` | `0.2.0.0` |

Early v0.3.0 development builds used separate `KRPC.MissionOverview.dll` and `KRPC.VesselScience.dll` files. The current installer backs up and removes those superseded files before installing `WoobiesControlStats`, preventing duplicate kRPC service registration.

## What is preserved

- Launcher component selection and a package-local Python environment.
- The selected KSP installation path stored under `%LOCALAPPDATA%\WoobiesMissionControl`.
- Notes favorites stored outside the extracted package.
- Existing GameData service DLLs are backed up before replacement.

Panel visibility is browser-local state. A new browser profile or cleared site data starts with the default v0.3.0 panel layout.

## Rollback

Stop v0.3.0, close KSP, and reinstall the service set from the older release you intend to run. Do not mix an older dashboard runtime with an arbitrary newer DLL set. The launcher checks installed and packaged versions before repair.
