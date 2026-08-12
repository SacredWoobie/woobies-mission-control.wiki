# Launcher and Service Maintenance

> Applies to Woobie's Mission Control v0.6.0.

## What the launcher manages

- Starts and stops the Dashboard feed and optional ESP32 bridge independently.
- Adds dependencies later for a component skipped during first-run setup.
- Remembers the selected KSP installation.
- Scans KSP, kRPC, MechJeb, supported mods, and Mission Control service versions and layout.
- Offers read-only compatibility findings and suggested corrections.
- Tests a live kRPC connection and expected registered services.
- Installs or repairs only the four allowlisted Mission Control KSP services.
- Checks GitHub for stable releases and shows version-specific What's New notes.
- Reports optional Notes and System Heat detection.

## Compatibility preflight

Select the main KSP folder that contains `GameData`. The launcher checks:

- KSP installation identity and version;
- duplicate or misplaced core kRPC, MechJeb, and Mission Control DLLs;
- installed kRPC, KRPC.WoobiesMechJeb, and MechJeb 2 versions;
- kRPC address, RPC port, stream port, automatic server start, and related saved settings;
- installed versus packaged Mission Control service versions and SHA-256 hashes.

An untested version is not automatically treated as broken. **Review fixes** explains the observed value, the accepted or required value, and a suggested correction.

If the launcher detects that the complete Mission Control release is itself
inside the selected KSP installation's `GameData`, it identifies that placement
as the likely source of packaged-DLL duplicates and directs you to move the
complete release folder outside `GameData`. Other duplicate or misplaced DLLs
are still reported normally.

## Mission Control KSP services

| Folder and DLL | v0.6.0 version | Purpose |
| --- | --- | --- |
| `WoobiesControlStats/WoobiesControlStats.dll` | `0.2.16.0` | Roster, science, stock thermal data, contract deadlines, packed Flight/resources telemetry, persistent vessel-damage history, KAC recovery, and guarded vessel actions |
| `KRPC.StageStats/KRPC.StageStats.dll` | `0.2.10.0` | Flight/editor staging, bounded packed Flight stage snapshots, TWR ranges, and VAB/SPH Craft Summary |
| `KRPC.SystemHeat/KRPC.SystemHeat.dll` | `0.2.11.0` | System Heat loops, electrical sources, reactors/radiators, and packed heat/electricity telemetry |
| `KRPC.WoobiesMechJeb/KRPC.WoobiesMechJeb.dll` | `0.8.10.0` | MechJeb 2.15.3 staging and mission-transfer bridge |

Green means an installed DLL exactly matches the packaged repair copy. Amber can indicate a current installed version for which this package has no matching repair copy. Missing, outdated, mismatched, or unverifiable changed DLLs appear in red.

## Install / Repair safeguards

- Close KSP before using Install / Repair.
- The launcher changes only the four service locations listed above.
- Existing DLLs are backed up under `%LOCALAPPDATA%\WoobiesMissionControl\dll_backups`.
- Replacements are verified after copying.
- Migration backs up and removes superseded `KRPC.MissionOverview.dll`,
  `KRPC.VesselScience.dll`, and upstream `GameData\kRPC\KRPC.MechJeb.dll`
  copies that would otherwise duplicate a registered service.

## Test connection

Run the test only after loading a save and entering an active KSP scene. It confirms:

1. kRPC responds at the configured endpoint;
2. the responding server looks like the selected installation;
3. services expected from installed integration DLLs are registered.

If a DLL is present but its service is unavailable, restart KSP, reload the save, and inspect `KSP.log` for assembly-load or service-registration errors.

## Updates and changelog

The launcher can perform a cached check against GitHub's public Releases API, open the release page, and show the current changelog. Automatic checks can be disabled; **Check now** remains available. Update checks do not upload telemetry or a GitHub token.
