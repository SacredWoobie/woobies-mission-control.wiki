# Upgrading to v0.5.1

Version 0.5.1 adds authoritative live contract deadlines and dashboard
foundation safeguards while preserving the v0.5.0 launcher, layouts, planner
storage, and service compatibility boundaries.

## Upgrade

1. Download and extract the complete v0.5.1 package into a fresh writable
   folder outside KSP's `GameData`.
2. Close KSP.
3. Run `Dashboard\Start KSP Dashboard.bat` from the new package.
4. Select the KSP folder that contains `GameData`.
5. Use **Install / Repair** to update WoobiesControlStats to `0.2.7`. The other
   three service versions are unchanged from v0.5.0.
6. Restart KSP, load a save, and start the Dashboard feed.

Keep the package's `Dashboard` and `GameData` folders together. Existing
mission plans, launcher settings, Notes/KAC configuration, shared planner
storage, and dashboard panel preferences remain compatible.

## What changed

- Active Contracts can now read the authoritative KSP deadline through the new
  read-only MissionOverview API in WoobiesControlStats 0.2.7.
- Compact contract rows show a countdown without seconds; below one day they
  use minutes. Expanded briefings show the absolute KSP due date and universal
  time instead.
- Missing deadline data remains omitted, so an older or unavailable service
  does not produce a false zero, expired state, or invented date.
- Shared CSS roles, an 8 px minimum text size, and automated token/contrast
  checks improve consistency across both production stylesheets.
- GitHub CI now runs the Python suite and locked frontend CSS, unit, build,
  Chrome, and Edge checks for product pull requests.

## v0.5.1 service set

| Service | Version |
| --- | --- |
| WoobiesControlStats | `0.2.7` |
| KRPC.StageStats | `0.2.7` |
| KRPC.SystemHeat | `0.2.9` |
| KRPC.WoobiesMechJeb | `0.8.6` |

Only WoobiesControlStats changes from v0.5.0. The launcher backs up the prior
DLL before installing the exact packaged replacement.

## First checks after upgrading

- Open Mission Control in a Career save with active contracts.
- Confirm a contract with a deadline shows a compact countdown.
- Open that contract and confirm the expanded briefing shows the absolute due
  date and universal time.
- Confirm contracts without deadline data do not reserve an empty value or
  display a fabricated date.
- Run the launcher's read-only `--check` diagnostic if any packaged component
  does not report ready.

## Roll back

Close KSP and use the complete v0.5.0 package's launcher. **Install / Repair**
will restore its packaged WoobiesControlStats 0.2.6 service while leaving the
other three service versions unchanged. Shared planner, Notes, and launcher
data remain compatible; keep those files if you later return to v0.5.1.
