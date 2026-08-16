# Launcher and Service Maintenance

> Applies to Woobie's Mission Control v0.8.0.

## What the launcher manages

- Starts and stops the Dashboard feed and optional ESP32 bridge independently.
- Adds dependencies later for a component skipped during first-run setup.
- Remembers the selected KSP installation.
- Scans KSP, kRPC, MechJeb, supported mods, and Mission Control service versions and layout.
- Offers read-only compatibility findings and suggested corrections.
- Tests a live kRPC connection and expected registered services.
- Installs or repairs only the four allowlisted Mission Control KSP services.
- Checks GitHub for stable releases and shows version-specific What's New notes.
- Reports optional zer0Kerbal's Notes (Kollege Ruled), including whether its
  detected version matches the tested `0.17.0.0` release, and System Heat.
- Configures an optional second dashboard listener for trusted private-network
  devices while preserving local loopback access.

The v0.8.0 workbench uses two columns when space permits and a single-column
fallback on narrower windows. Its larger resizable Mission Log supports Feed,
Preflight, and Warnings filters, warning counts, copy, clear, and follow-tail
controls without removing any launcher action.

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

| Folder and DLL | v0.8.0 version | Purpose |
| --- | --- | --- |
| `WoobiesControlStats/WoobiesControlStats.dll` | `0.2.21.0` | Roster, science, stock thermal data, contract deadlines, packed Flight/resources telemetry, persistent vessel-damage history, KAC recovery, guarded vessel actions, and the Editor electrical snapshot |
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

## Trusted-LAN controls

**Allow local network access** is off by default. When enabled, Mission Control
keeps `127.0.0.1:8090` available and adds a second listener on the selected
active RFC1918 IPv4 address. **Refresh** rescans the host, and **Copy LAN URL**
copies the address for a trusted device.

The first off-to-on transition shows **Enable trusted-LAN dashboard access?**.
The warning explains that there is no authentication or encryption and that a
peer can view telemetry, finances, contracts, Notes, and vessel information and
issue every dashboard command, including recovery or termination, system
controls, and maneuver-node creation. **Remember that I understand this
warning** is off by default; without it, the warning returns every time LAN
access is enabled.

Changing LAN enablement or address stops a running feed so displayed settings
cannot differ from its active listeners. Click **Start** again. With LAN access
enabled, Start leaves the host browser closed; **Open dashboard** explicitly
opens the local loopback view.

The launcher rejects loopback, wildcard, public, stale, and unavailable LAN
selections. It does not create firewall rules. If Windows prompts, allow access
on **Private networks only**, never Public networks. See
[Network and Safety](Network-and-Safety) before enabling this feature.

## Updates and changelog

The launcher performs a cached check against GitHub's public Releases API and
can open the release page or show the current changelog. Automatic checks can
be disabled; **Check now** remains available. Update checks do not upload
telemetry or a GitHub token.

Version 0.6.1 introduced managed-runtime updates, and eligible packages can
install v0.8.0 through the explicitly confirmed flow. Version 0.6.0 and older
packages, source checkouts, and packages without a valid
`WMC-INSTALL-MANIFEST.json` must use the normal full ZIP.

When a newer installable release is available, **Review & install** shows the
target version and managed-file review before asking for explicit confirmation.
The updater then:

1. accepts only the canonical stable release from this repository when GitHub
   reports it immutable;
2. requires the uniquely named runtime-update ZIP and checksum assets;
3. verifies GitHub's SHA-256 digests, the checksum sidecar, archive paths,
   limits, and every manifest file hash before staging;
4. stops the launcher's owned Dashboard/control-pad process tree and hands the
   transaction to an external helper;
5. backs up every managed target, applies and verifies the package update, runs
   the launcher's health check, and requires restart acknowledgement; and
6. rolls back on failure or recovers an interrupted transaction on the next
   launch.

Only files listed in the package's managed manifest can be replaced. The local
`.venv`, settings, planner data, logs, README/gallery files, and unknown files
remain user-owned. The package's four `GameData` folders are managed repair
copies, but the updater never follows the selected KSP path and never writes
the live KSP `GameData` folder.

**View release** remains the manual fallback when a release is not installable
in-app. See [Upgrading to v0.8.0](Upgrading-to-v0.8.0) for the in-app and
full-package upgrade paths.
