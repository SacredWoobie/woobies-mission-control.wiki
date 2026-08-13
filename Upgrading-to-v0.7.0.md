# Upgrading to v0.7.0

Version 0.7.0 adds the Flight instrument plate and the read-only VAB/SPH
electricity planner. It is also the first public successor that v0.6.1's
managed-runtime updater can install.

## Upgrade from v0.6.1 in the launcher

1. Stop KSP before repairing any service DLLs.
2. Open the v0.6.1 launcher and select **Check now**.
3. Select **Review & install** for v0.7.0.
4. Review the release notes, managed-file scope, and any local differences,
   then explicitly confirm the update.
5. Allow the launcher and its owned Dashboard/control-pad components to close
   while the external helper applies, verifies, and restarts the package.
6. Run **Install / Repair** with KSP closed so the live KSP installation receives
   WoobiesControlStats `0.2.21`.
7. Start KSP, load a save, run **Test connection**, and start Dashboard Feed.

The updater preserves the package-local `.venv`, settings, planner data, logs,
README/gallery files, and unknown files. It updates the package's four service
repair copies but never follows the selected KSP path or writes live KSP
`GameData`; **Install / Repair** remains that separate, KSP-closed action.

## Full-package upgrade

Use the complete ZIP if you are on v0.6.0 or older, the launcher says the
release is not installable, or you prefer a clean package:

1. [Download the complete v0.7.0 ZIP](https://github.com/SacredWoobie/woobies-mission-control/releases/download/v0.7.0/Woobies-Mission-Control-v0.7.0.zip).
2. Stop the old Dashboard/control-pad components and close the old launcher.
3. Extract v0.7.0 into a fresh writable folder outside KSP's `GameData`.
4. Keep the top-level `Dashboard` and `GameData` folders together.
5. Run `Dashboard\Start KSP Dashboard.bat` and complete first-run setup.
6. Select the KSP folder that contains `GameData`, close KSP, and use
   **Install / Repair**.
7. Start KSP, load a save, run **Test connection**, and start Dashboard Feed.

If upgrading from before v0.6.0, install the complete official kRPC 0.6.0 KSP
package as well. Do not mix kRPC 0.5.4 and 0.6.0 server files.

## What changed

- Flight now uses one hardware-style instrument plate for MONITOR/PLAN
  selection, Master Warning, annunciators, and workspace rebalance.
- The VAB/SPH now includes a read-only electricity planner with generated and
  consumed ledgers, battery endurance, eclipse survival, daylight recharge,
  and recurring-orbit checks.
- Dynamic Battery Storage supplies the preferred Editor electrical model when
  available; supported stock modules remain the fallback.
- Editor electrical data clears on New Craft and refreshes after normal editor
  events or a bounded compatibility check for third-party PAW actions.
- Wide Editor layouts keep staging and resources central and add a dedicated
  companion column when a saved plan is pinned.
- Saved Delta-V plan confirmations and errors remain visible in a reserved
  header row beside the save actions.

## v0.7.0 service set

| Service | Version |
| --- | --- |
| WoobiesControlStats | `0.2.21` |
| KRPC.StageStats | `0.2.10` |
| KRPC.SystemHeat | `0.2.11` |
| KRPC.WoobiesMechJeb | `0.8.10` |

Only WoobiesControlStats changes from v0.6.1. Use the v0.7.0 packaged repair
copy rather than rebuilding or mixing service versions.

## First checks after upgrading

- Run `"Start KSP Dashboard.bat" --check` and confirm Runtime updater,
  Dashboard, and any selected ESP32 component report READY.
- Use **Check now** and confirm v0.7.0 is current rather than offered again.
- Confirm all four Mission Control services report current.
- In the VAB or SPH, confirm New Craft clears the prior electrical values and
  that adding or toggling a supported part refreshes its EC/s rate.
- In Flight, switch between MONITOR and PLAN and confirm the instrument plate,
  annunciators, and Rebalance control remain visible.

## Roll back

Keep the old complete package until v0.7.0 is accepted. Stop Mission Control
and launch the older package from its own folder. With KSP closed, use that
package's **Install / Repair** if you also need to restore its service set.
Shared planner, Notes, launcher, and dashboard preference data remain
compatible, but the v0.7.0 Editor electricity service requires
WoobiesControlStats `0.2.21`.
