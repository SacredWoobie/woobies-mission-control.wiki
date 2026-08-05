# Upgrading to v0.4.3

Version 0.4.3 adds Flight science-lab operations, fusion and fission reactor
telemetry and controls, guarded System Heat radiator-loop controls, improved
solar and current-stage resource coverage, and several Flight layout,
connection, docking, and mission-planning refinements.

## Upgrade

1. Download and extract the complete v0.4.3 package into a fresh writable
   folder outside KSP's `GameData`.
2. Close KSP.
3. Run `Dashboard\Start KSP Dashboard.bat` from the new package.
4. Select the KSP folder that contains `GameData`.
5. Use **Install / Repair** and confirm all four packaged services match.
6. Restart KSP, load a save, and start the Dashboard feed.

Keep the package's `Dashboard` and `GameData` folders together. Existing
mission plans, launcher settings, panel visibility, Notes/KAC configuration,
and shared planner storage remain compatible; browser storage does not need to
be cleared.

## v0.4.3 service set

| Service | Version |
| --- | --- |
| WoobiesControlStats | `0.2.6` |
| KRPC.StageStats | `0.2.7` |
| KRPC.SystemHeat | `0.2.9` |
| KRPC.WoobiesMechJeb | `0.8.6` |

The new ControlStats service supplies research-lab telemetry and actions. The
new System Heat service supplies fusion/fission controls and radiator-loop
actions. Use the complete matched set; do not retain older copies elsewhere in
`GameData`.

## First checks after upgrading

- Confirm the launcher reports all four Mission Control services as current.
- In Flight, confirm vessel-total and current-stage resources populate.
- With a research lab aboard, verify stored data, science, crew, and research
  state before using a lab action or alarm.
- Verify reactor output and life against the part PAW before using a reactor
  control for the first time.
- Confirm controllable heat loops offer **ACTIVATE** or **DEACTIVATE**;
  permanently active radiators should say **NON-RETRACTABLE**.
- If RemoteTech is not the active communications provider, Signal Delay should
  be absent rather than showing a misleading fallback.

## Roll back

Close KSP and use the complete v0.4.2 package's launcher to reinstall its exact
service set. Keep the automatic DLL backups until the rollback has been
accepted in KSP.
