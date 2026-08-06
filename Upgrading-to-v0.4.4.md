# Upgrading to v0.4.4

Version 0.4.4 keeps the launcher usable on laptop-height displays and gives a
specific explanation when the complete release was extracted inside KSP's
`GameData`. Dashboard behavior and the four-service set are unchanged from
v0.4.3.

## Upgrade

1. Download and extract the complete v0.4.4 package into a fresh writable
   folder outside KSP's `GameData`.
2. Close KSP.
3. Run `Dashboard\Start KSP Dashboard.bat` from the new package.
4. Select the KSP folder that contains `GameData`.
5. Confirm all four Mission Control services report current. Use
   **Install / Repair** only if requested.
6. Restart KSP, load a save, and start the Dashboard feed.

Keep the package's `Dashboard` and `GameData` folders together. Existing
mission plans, launcher settings, panel visibility, Notes/KAC configuration,
and shared planner storage remain compatible.

## What changed

- The update header stays visible while the operational launcher sections
  scroll together on shorter displays.
- Mission Log has its own independently scrollable, resizable area.
- If the complete release is below KSP's `GameData`, the launcher explains why
  its packaged service DLLs appear duplicated or misplaced and directs you to
  move the complete folder outside `GameData`.

## v0.4.4 service set

| Service | Version |
| --- | --- |
| WoobiesControlStats | `0.2.6` |
| KRPC.StageStats | `0.2.7` |
| KRPC.SystemHeat | `0.2.9` |
| KRPC.WoobiesMechJeb | `0.8.6` |

These are the same service versions shipped with v0.4.3. No DLL upgrade is
needed when the launcher already reports all four services as current.

## First checks after upgrading

- Resize the launcher vertically and confirm the controls pane scrolls to every
  section while Mission Log remains available below it.
- Confirm the selected KSP folder is the folder containing `GameData`, not
  `GameData` itself.
- If the launcher warns that the release is inside `GameData`, close it, move
  the complete extracted release elsewhere, reopen it, and refresh status.

## Roll back

Close KSP and use the complete v0.4.3 package's launcher. The service set is
unchanged, so rollback affects only the launcher and packaged dashboard files.
