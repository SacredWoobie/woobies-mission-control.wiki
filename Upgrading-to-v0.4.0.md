# Upgrading to v0.4.0

Version 0.4.0 adds saved mission planning and replaces the older MechJeb kRPC
bridge. Extract it as a new package rather than copying files over an existing
Dashboard folder.

## Recommended upgrade

1. Stop the old Dashboard feed and ESP32 bridge.
2. Close KSP.
3. Extract v0.4.0 into a new folder outside `GameData`.
4. Run `Dashboard\Start KSP Dashboard.bat` and complete setup in the new
   package.
5. Select the existing KSP installation.
6. Review **Mission Control KSP services** and run **Install / Repair**.
7. Restart KSP, load a save, use **Test connection**, and start the new feed.

The installer backs up the replaced service DLLs before copying anything. It
also removes superseded Mission Control services and the older
`GameData\kRPC\KRPC.MechJeb.dll`, which cannot be loaded beside
`KRPC.WoobiesMechJeb`.

## v0.4.0 service set

| Service | Version |
| --- | --- |
| WoobiesControlStats | `0.2.1` |
| KRPC.StageStats | `0.2.5` |
| KRPC.SystemHeat | `0.2.2` |
| KRPC.WoobiesMechJeb | `0.8.6` |

MechJeb 2 `2.15.3.0` is the accepted companion version. See
[Mods and Compatibility](Mods-and-Compatibility) before changing MechJeb or
kRPC versions.

## Saved local state

Browser-local panel visibility remains on the same browser profile. Notes
favorites and launcher settings remain under
`%LOCALAPPDATA%\WoobiesMissionControl`.

Mission-planning records also use that local Mission Control folder. If an
earlier development build created planner data, v0.4.0 validates and migrates
supported records when it loads them. Keep the generated backup files until
the new dashboard has opened your saved plans successfully.

## Returning to an older release

Stop v0.4.0, close KSP, and reinstall the exact service set from the older
release you intend to use. Do not mix an older dashboard runtime with the
v0.4.0 DLL set.
