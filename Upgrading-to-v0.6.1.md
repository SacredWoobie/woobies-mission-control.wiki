# Upgrading to v0.6.1

Version 0.6.1 adds the managed-runtime updater used by future compatible
Mission Control releases. Dashboard behavior, kRPC 0.6.0 compatibility, and
the four packaged Mission Control service versions are unchanged from v0.6.0.

## One-time full-package upgrade

Version 0.6.0 and older packages do not contain the trusted external update
helper or managed install manifest. They cannot update themselves to v0.6.1.

1. [Download the complete v0.6.1 ZIP](https://github.com/SacredWoobie/woobies-mission-control/releases/download/v0.6.1/Woobies-Mission-Control-v0.6.1.zip).
2. Stop the old Dashboard/control-pad components and close the old launcher.
3. Close KSP before repairing service DLLs.
4. Extract the complete v0.6.1 package into a fresh writable folder outside
   KSP's `GameData`. Keep its top-level `Dashboard` and `GameData` folders
   together.
5. Run `Dashboard\Start KSP Dashboard.bat` from the v0.6.1 package and complete
   first-run setup.
6. Select the KSP folder that contains `GameData`. If upgrading from v0.6.0,
   the four installed services should already match; use **Install / Repair**
   only when the launcher requests it.
7. Start KSP, load a save, run **Test connection**, and start the Dashboard
   feed.

If upgrading from a version before v0.6.0, also install the complete official
kRPC 0.6.0 KSP package and let **Install / Repair** place the current four
Mission Control services. Do not mix kRPC 0.5.4 and 0.6.0 server files.

## What the updater manages

The v0.6.1 package includes `WMC-INSTALL-MANIFEST.json`, a compact update
contract, and an external transaction helper. For a future compatible release,
it can replace only package-managed runtime files rather than downloading and
extracting the complete release ZIP.

Before installation, the updater requires:

- the canonical stable GitHub release and tag;
- GitHub to report the release immutable;
- the uniquely named runtime-update ZIP and checksum assets in an uploaded
  state with SHA-256 digests;
- agreement between GitHub's digest, the checksum sidecar, and the downloaded
  ZIP; and
- a safe archive whose paths, sizes, file list, hashes, services, product
  version, and updater protocol match its manifests.

The external helper stops the launcher's owned component tree, waits for the
launcher to exit, backs up every managed target, applies and verifies the new
files, runs the launcher health check, and requires a successful restart
acknowledgement. A failure rolls the transaction back; the next launch detects
and recovers an interrupted transaction.

The updater preserves the package-local `.venv`, setup/runtime logs, settings,
planner data, README/gallery files, and unknown user files. It updates the
package's four `GameData` repair copies when required, but it never follows the
selected KSP path and never writes the live KSP `GameData` folder. **Install /
Repair** remains the separate, KSP-closed action for live service DLLs.

## Using a future in-app update

When the launcher reports a newer compatible release:

1. Select **Check now** if the cached result is not current.
2. Select **Review & install** beside the update controls.
3. Review the target version, release notes, managed-file scope, and any local
   differences.
4. Confirm installation. Allow the launcher and its owned components to close
   while the external helper completes the transaction and restarts Mission
   Control.
5. If the release cannot be installed safely, use **View release** and the
   normal full-package upgrade instead.

Automatic update checks can be disabled without disabling **Check now**.
Mission Control never installs an update silently.

## v0.6.1 service set

| Service | Version |
| --- | --- |
| WoobiesControlStats | `0.2.16` |
| KRPC.StageStats | `0.2.10` |
| KRPC.SystemHeat | `0.2.11` |
| KRPC.WoobiesMechJeb | `0.8.10` |

These are unchanged from v0.6.0. A dashboard-only v0.6.1 upgrade does not
require rebuilding or version-bumping any service DLL.

## First checks after upgrading

- Run `"Start KSP Dashboard.bat" --check` and confirm **Runtime updater:
  READY**, Dashboard READY, and any selected ESP32 component READY.
- Use **Check now** and confirm v0.6.1 is recognized as the current release;
  **Review & install** should not offer the same version.
- Confirm the four Mission Control services remain current.
- Load the scenes and workflows you normally use. v0.6.1 intentionally keeps
  the v0.6.0 dashboard and telemetry behavior.

## Roll back

Keep the old complete package until the new one is accepted. Stop Mission
Control and launch the older package from its own folder. If rolling back below
v0.6.0, restore the complete kRPC and Mission Control service set required by
that release with KSP closed. Shared planner, Notes, launcher, and dashboard
preference data remain compatible between v0.6.0 and v0.6.1.
