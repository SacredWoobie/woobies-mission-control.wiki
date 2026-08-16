# Troubleshooting

## Dashboard opens but remains offline or linking

1. Confirm Dashboard Feed is still running in the launcher.
2. Load a KSP save and enter Space Center, Tracking Station, the VAB/SPH, or Flight.
3. Confirm kRPC is running at `127.0.0.1`, RPC `50000`, stream `50001`.
4. Use **Test connection** in the launcher.
5. Confirm no other process is using Mission Control port `8090`.

The main menu is not sufficient because kRPC stops its servers while no save is loaded.

## Test connection reports WinError 10061

Nothing accepted the connection at the configured kRPC address and port. Check that a save is loaded, the kRPC server is started, and RPC is `50000`. Mission Control's `8090` port is not a replacement kRPC endpoint.

## A service DLL is installed but unavailable

Close and restart KSP, load the save again, and retest. Inspect `KSP.log` for assembly-load or kRPC service-registration errors. Use Install / Repair with KSP closed when a matching repair copy is available.

Older installations may contain superseded `KRPC.MissionOverview.dll`,
`KRPC.VesselScience.dll`, or `GameData\kRPC\KRPC.MechJeb.dll` files. The
v0.8.0 installer backs them up and removes them automatically.

## Launcher reports packaged service DLLs as duplicate or misplaced

Check where the complete Mission Control release was extracted. If its
top-level folder is anywhere below KSP's `GameData`, move the complete release
folder to another writable location, reopen the launcher, and refresh status.
Do not delete the four service folders that **Install / Repair** placed in their
normal `GameData` locations.

## Review & install is unavailable

Version 0.6.1 is the first updater-capable package and eligible packages can
install v0.8.0 through **Review & install**. Version 0.6.0 and older
installations, source checkouts, and packages without a valid managed install
manifest must download and extract the complete v0.8.0 ZIP.

For a future in-app update, confirm:

- **Check now** reports a version newer than the running launcher;
- the launcher is running from a complete extracted release outside KSP
  `GameData`;
- updater-critical package files were not manually replaced; and
- the published release is stable, immutable, and contains its runtime-update
  ZIP and checksum.

Use **View release** for the full-package fallback when the launcher explains
that a release is not installable in-app.

## An update rolled back or needs recovery

Run `Start KSP Dashboard.bat` again. The launcher checks `.wmc-update` before
normal startup and safely rolls back or clears an interrupted transaction when
possible. Use `"Start KSP Dashboard.bat" --check` to see whether an update is
still pending.

Keep the complete package in a writable folder and check antivirus or file
permissions if replacement was blocked. Do not delete `.wmc-update` while the
launcher reports an active transaction; its journal, backup, and `update.log`
are the recovery evidence. Review logs for private paths before sharing them.
The updater never repairs live KSP service DLLs—use **Install / Repair** with
KSP closed for that separate operation.

## A trusted device cannot open the LAN URL

1. Confirm **Allow local network access** is enabled and Dashboard Feed is
   running. Changing the LAN setting or address stops the feed until you click
   **Start** again.
2. Choose **Refresh**, confirm the selected address is still active, and use
   **Copy LAN URL** again. Do not substitute `localhost` or `127.0.0.1` on the
   second device.
3. Confirm both devices are on the same trusted private network and that a VPN,
   guest Wi-Fi isolation, or multiple adapters are not routing them differently.
4. If Windows prompted, allow Python/Mission Control on **Private networks
   only**. Mission Control does not create firewall rules automatically.
5. Keep port `8090` private. Do not add router forwarding or a Public-network
   firewall rule to make the connection work.

With LAN access enabled, **Start** intentionally does not open the host's
browser. Choose **Open dashboard** for the host's local loopback tab.

## Kerbal Alarm Clock says unavailable

1. Confirm Kerbal Alarm Clock Updated is installed and working in KSP.
2. Confirm `WoobiesControlStats 0.2.21` is installed and registered.
3. Restart KSP completely, load the save, and allow a few seconds for KAC's API to initialize.
4. Run **Test connection** again.

The service includes a scene-safe bootstrap that waits for KAC and retries the official kRPC bridge initializer. Module Manager cannot control plugin assembly load order and is not the fix for this issue.

## Heat Management is missing System Heat

Check the launcher's System Heat detection and verify `KRPC.SystemHeat 0.2.11`
is registered. When System Heat is missing, unavailable, or has no
active-vessel loops, the panel intentionally uses stock thermal monitoring in
watts.

## A radiator loop says NON-RETRACTABLE

The loop is online and cooling, but at least one active radiator exposes no
native retract or shutdown action in KSP. This is a physical/control limitation
of that radiator set, not a telemetry failure. Use the part PAW to confirm its
available actions; Mission Control will not fabricate a stop control.

## Craft Summary works but editor staging is blank

Craft Summary comes from StageStats. Full staging simulation additionally
requires MechJeb 2 `2.15.3.0` and `KRPC.WoobiesMechJeb 0.8.10`. Review the
compatibility preflight and restart KSP after changing DLLs.

## Editor staging remains on Recalculating

Confirm MechJeb 2 `2.15.3.0`, `KRPC.StageStats 0.2.10`, and
`KRPC.WoobiesMechJeb 0.8.10` are installed, then restart KSP. A terminal
decoupler-only stage is valid and should appear with zero delta-v; it should
not prevent earlier powered stages from publishing.

## Editor electricity is stale, empty, or shows an unexpected zero

Confirm `WoobiesControlStats 0.2.21` is installed and registered, then reopen
the VAB/SPH or restart KSP after changing DLLs. **New Craft** should clear the
previous craft immediately. Part additions and most PAW changes refresh at
once; third-party actions that omit KSP's normal editor-change event are picked
up by a bounded compatibility refresh, so allow about one second.

When Dynamic Battery Storage is still initializing, the panel reports warming
instead of treating retained values as current. If that integration is absent,
supported stock producer and consumer modules remain available as a fallback.
Check a part's active PAW state in KSP when an antenna or other conditional load
does not match the expected rate.

## Stock SAS reports Off

Verify stock SAS is actually engaged and the vessel has SAS capability. When Smart A.S.S controls attitude, the tile intentionally reports **Smart A.S.S (MechJeb)** rather than stock SAS. Very brief stock-SAS toggles are filtered to avoid flicker.

## Consumables show 0/0 for the current stage

If vessel totals are correct but a stage row is not, use Install / Repair to
confirm `KRPC.StageStats 0.2.10`, then restart KSP. Reverts and scene changes
should rebuild stage/resource snapshots; stale older service DLLs can prevent
that lifecycle behavior.

## Saved plans are missing or show a storage error

- Confirm the dashboard footer says `PLANS · SHARED FILE`.
- Check that `%LOCALAPPDATA%\WoobiesMissionControl` is writable by the current
  Windows account.
- Stop duplicate old Dashboard feeds before starting the v0.8.0 feed.
- Keep the planner backup files if recovery is reported; do not replace them
  with browser-local data from an older development build.

## A vessel action is rejected

Select the vessel again after docking, reconnecting, changing scenes, or any
other event that may replace its kRPC object identity. Mission Control
intentionally rejects actions against stale vessel detail. Termination also
requires the packaged `WoobiesControlStats 0.2.21`; recovery remains governed by KSP's stock
recoverability rule.

## Create KSP node does nothing

Reloading or reconnecting intentionally invalidates an uncommitted maneuver
preview. The current interface returns to **Check maneuver** instead of
offering creation against that stale preview. Run the check again, review the
new active-orbit burn, then select **Create KSP node**.

If the dashboard reports `NODE CREATED` but no node appears in KSP, confirm the
same vessel is still active and inspect `KSP.log` for WoobiesMechJeb errors.

## Notes does not appear

- Select the main KSP folder in the launcher and restart Dashboard Feed.
- Confirm zer0Kerbal's Notes (Kollege Ruled) is installed. Mission Control
  v0.8.0 is tested with Notes `0.17.0.0`.
- Confirm Notes stores files under `GameData\Notes\Plugins\PluginData\notes` or the accepted lowercase `GameData\notes` variant.
- For a Ship Log, confirm the vessel name matches KSP exactly.

## ESP32 is not found

Check Device Manager for the COM port and confirm the appropriate CP210x or CH340 driver is installed. If multiple candidates exist, set `SERIAL_PORT = "COM5"` near the top of `panel_bridge.py`, replacing `COM5` with the real port.

## First-run setup failed

Run `Start KSP Dashboard.bat` again; it repairs the local `.venv`. Review `mission_control_setup.log` after removing any sensitive local paths.

For a read-only diagnostic:

```bat
"Start KSP Dashboard.bat" --check
```

## Reporting a problem

Include:

- KSP and Python versions;
- relevant mod versions;
- affected Dashboard component and KSP scene;
- what the launcher compatibility scan and Test connection report;
- a short sanitized log excerpt and reproduction steps.

Do not publish save files, authentication material, or logs containing private paths or other information you do not want public. [Open an issue](https://github.com/SacredWoobie/woobies-mission-control/issues/new) when the problem is repeatable.
