# Upgrading to v0.6.0

Version 0.6.0 updates Mission Control to kRPC 0.6.0, reduces recurring Flight
telemetry work, and adds persistent vessel-damage monitoring. Existing planner,
Notes, launcher, and dashboard preference data remain compatible.

## Upgrade

1. Download and extract the complete v0.6.0 package into a fresh writable
   folder outside KSP's `GameData`.
2. Close KSP.
3. Install the complete official kRPC 0.6.0 KSP package. Do not mix its DLLs
   with an older kRPC installation.
4. Run `Dashboard\Start KSP Dashboard.bat` from the new Mission Control package.
5. Select the KSP folder that contains `GameData`.
6. Use **Install / Repair** to install the four packaged v0.6.0 Mission Control
   services.
7. Restart KSP, load a save, use **Test connection**, and start the Dashboard
   feed.

Keep the package's `Dashboard` and `GameData` folders together. First-run setup
creates a package-local Python environment with kRPC `0.6.0` and protobuf
`7.35.1`; it does not alter system Python packages.

## What changed

- Flight identity, clock, thrust, navball, motion, orbit, stage, CommNet, SAS,
  resources, staging, heat, and electricity can use bounded packed snapshots
  from the new services. Older or temporarily unavailable services retain the
  established same-cycle or same-poll fallbacks.
- Resource cadence, topology caching, shared per-cycle Flight context, and
  lifecycle-aware MechJeb/Smart A.S.S polling reduce recurring kRPC work while
  preserving dashboard fields and control authority.
- Unexpected part losses persist with the save and remain actionable until
  their branch is deliberately discarded. Normal staging, undocking, clamp
  release, fairing jettison, and EVA construction remain quiet.
- Broken deployables, wheels, reaction wheels, and conservative mod failure
  signals raise Master Warning through the DAMAGE annunciator and open a
  focused affected-part report.
- RemoteTech and Smart A.S.S remain authoritative when active. Mission Control
  still does not fly the vessel or execute maneuver nodes.

## v0.6.0 service set

| Service | Version |
| --- | --- |
| WoobiesControlStats | `0.2.16` |
| KRPC.StageStats | `0.2.10` |
| KRPC.SystemHeat | `0.2.11` |
| KRPC.WoobiesMechJeb | `0.8.10` |

All four services change from v0.5.1. With KSP closed, **Install / Repair**
backs up the existing DLLs and verifies the exact packaged replacements.

## First checks after upgrading

- Run `"Start KSP Dashboard.bat" --check` and confirm Dashboard and any selected
  ESP32 component report ready.
- Load a save and confirm all four Mission Control services report current.
- In Flight, confirm Ascension, Consumables, Staging, heat/electricity, and
  RemoteTech or stock CommNet data remain live through a scene change or revert.
- Open DAMAGE and confirm its focused report opens and closes correctly. A
  healthy vessel may legitimately show no active damage.
- If using Smart A.S.S or maneuver planning, confirm attitude authority and the
  preview-then-confirm node boundary remain unchanged.

## Roll back

Close KSP and restore the complete kRPC version required by the older Mission
Control release before using that release's **Install / Repair** action. Do not
mix kRPC 0.5.4 and 0.6.0 server files or Mission Control service sets. Shared
planner, Notes, launcher, and dashboard preference data remain compatible.
