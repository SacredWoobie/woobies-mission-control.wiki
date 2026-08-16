# Upgrading to v0.8.0

Version 0.8.0 adds opt-in trusted-LAN dashboard access and reorganizes the
Windows launcher into a more compact responsive workbench. The selected four
Mission Control service DLL versions are unchanged from v0.7.4.

## Managed update

Use this path when the running launcher offers v0.8.0 through **Review &
install**:

1. Stop the Dashboard Feed and ESP32 bridge, then close KSP.
2. Select **Check now**.
3. Select **Review & install** for v0.8.0.
4. Review the release notes and local managed-file changes.
5. Confirm the installation and allow the external helper to finish.
6. Acknowledge the restart prompt and reopen Mission Control.

The updater verifies the immutable canonical release, GitHub and sidecar
SHA-256 digests, archive contents, and the managed-file manifest before
replacing files. It preserves the package-local `.venv`, settings, logs,
planner data, README/gallery files, and unknown files. It does not modify the
selected live KSP `GameData` folder.

Version 0.6.0 and older packages, source checkouts, and packages without a
valid `WMC-INSTALL-MANIFEST.json` cannot use the managed path.

## Full ZIP upgrade

Use this path for a first install, an ineligible package, or the manual
fallback:

1. [Download the complete v0.8.0 ZIP](https://github.com/SacredWoobie/woobies-mission-control/releases/download/v0.8.0/Woobies-Mission-Control-v0.8.0.zip).
2. Verify it with the published
   [SHA-256 checksum](https://github.com/SacredWoobie/woobies-mission-control/releases/download/v0.8.0/Woobies-Mission-Control-v0.8.0.zip.sha256).
3. Extract it into a fresh writable folder outside KSP's `GameData`.
4. Run `Dashboard\Start KSP Dashboard.bat` and complete the selected component
   setup.
5. Select the main KSP folder and refresh compatibility status.
6. With KSP closed, use **Install / Repair** only when the launcher reports a
   missing, mismatched, or unavailable repair copy.

Keep the old complete package until v0.8.0 is accepted. Existing shared planner
data, Notes favorites, launcher settings, and browser-local dashboard settings
remain compatible.

## v0.8.0 service set

| Service | Selected version |
| --- | --- |
| WoobiesControlStats | `0.2.21` |
| KRPC.StageStats | `0.2.10` |
| KRPC.SystemHeat | `0.2.11` |
| KRPC.WoobiesMechJeb | `0.8.10` |

No service DLL, telemetry-schema, or kRPC public-API change is included in
v0.8.0. Users already current on v0.7.4 should not need to repair the live KSP
service set.

## Trusted-LAN access after upgrading

Existing users start with **Allow local network access** off and no remembered
warning acknowledgement. The normal local dashboard remains at
`http://127.0.0.1:8090/`.

Before enabling LAN access, read [Network and Safety](Network-and-Safety). The
additional listener has no authentication or encryption and grants trusted
peers the same data and command access as the local dashboard. Choose an active
private IPv4 address, confirm the warning, start the feed again, and use **Copy
LAN URL** for the trusted device. If Windows prompts, allow access on Private
networks only.

While LAN access is enabled, **Start** intentionally leaves the host browser
closed. Use **Open dashboard** for a local loopback tab. Changing LAN
enablement or the selected address stops the feed until Start is selected
again.

## Acceptance checklist

- **Check now** reports v0.8.0 as current rather than offering it again.
- The launcher reports all four selected service DLLs as current when they are
  installed.
- **Test connection** succeeds after a KSP save and active scene are loaded.
- With LAN access off, Start opens the local dashboard at
  `http://127.0.0.1:8090/`.
- If LAN access is enabled, the copied URL works only from the intended trusted
  private network and the local **Open dashboard** action still works.
- The Mission Log filters, warning count, copy, clear, and follow-tail controls
  behave as expected.

If the managed transaction reports rollback or recovery, keep the
`.wmc-update` folder intact and see [Troubleshooting](Troubleshooting).
