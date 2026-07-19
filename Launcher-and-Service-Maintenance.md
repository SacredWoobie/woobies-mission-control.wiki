# Launcher and Service Maintenance

> Applies to Woobie's Mission Control v0.3.0. The v0.3.0 launcher retains the v0.2.4 compatibility and maintenance features while adding component-specific setup and the React loopback feed.

<p align="center">
  <a href="https://raw.githubusercontent.com/SacredWoobie/woobies-mission-control/v0.3.0/docs/images/v0.3.0/launcher.png">
    <img src="https://raw.githubusercontent.com/SacredWoobie/woobies-mission-control/v0.3.0/docs/images/v0.3.0/launcher.png" width="620" alt="Woobie's Mission Control v0.3.0 launcher">
  </a>
</p>

## What the launcher manages

- Starts and stops the Dashboard feed and optional ESP32 bridge independently.
- Adds dependencies later for a component skipped during first-run setup.
- Remembers the selected KSP installation.
- Scans KSP, kRPC, MechJeb, supported mods, and Mission Control service versions and layout.
- Offers read-only compatibility findings and suggested corrections.
- Tests a live kRPC connection and expected registered services.
- Installs or repairs only the three allowlisted Mission Control KSP services.
- Checks GitHub for stable releases and shows version-specific What's New notes.
- Reports optional Notes and System Heat detection.

## Compatibility preflight

Select the main KSP folder that contains `GameData`. The launcher checks:

- KSP installation identity and version;
- duplicate or misplaced core kRPC, MechJeb, and Mission Control DLLs;
- installed kRPC, KRPC.MechJeb, and MechJeb 2 versions;
- kRPC address, RPC port, stream port, automatic server start, and related saved settings;
- installed versus packaged Mission Control service versions and SHA-256 hashes.

An untested version is not automatically treated as broken. **Review fixes** explains the observed value, the accepted or required value, and a suggested correction.

## Mission Control KSP services

| Folder and DLL | v0.3.0 version | Purpose |
| --- | --- | --- |
| `WoobiesControlStats/WoobiesControlStats.dll` | `0.2.1.0` | Complete roster, stored science, stock thermal extensions, and KAC bridge recovery |
| `KRPC.StageStats/KRPC.StageStats.dll` | `0.2.1.0` | Flight/editor staging and VAB/SPH Craft Summary |
| `KRPC.SystemHeat/KRPC.SystemHeat.dll` | `0.2.0.0` | System Heat and electrical-generation telemetry |

Green means an installed DLL exactly matches the packaged repair copy. Amber can indicate a current installed version for which this package has no matching repair copy. Missing, outdated, mismatched, or unverifiable changed DLLs appear in red.

## Install / Repair safeguards

- Close KSP before using Install / Repair.
- The launcher changes only the three service locations listed above.
- Existing DLLs are backed up under `%LOCALAPPDATA%\WoobiesMissionControl\dll_backups`.
- Replacements are verified after copying.
- Migration from early v0.3.0 builds also backs up and removes superseded `KRPC.MissionOverview.dll` and `KRPC.VesselScience.dll` files.

## Test connection

Run the test only after loading a save and entering an active KSP scene. It confirms:

1. kRPC responds at the configured endpoint;
2. the responding server looks like the selected installation;
3. services expected from installed integration DLLs are registered.

If a DLL is present but its service is unavailable, restart KSP, reload the save, and inspect `KSP.log` for assembly-load or service-registration errors.

## Updates and changelog

The launcher can perform a cached check against GitHub's public Releases API, open the release page, and show the current changelog. Automatic checks can be disabled; **Check now** remains available. Update checks do not upload telemetry or a GitHub token.
