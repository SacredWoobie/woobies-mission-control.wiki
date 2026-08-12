# Network and Safety

## Local dashboard

Version 0.6.1 serves its compiled browser files and WebSocket telemetry from
`127.0.0.1:8090` by default. Both the interface and telemetry remain on the
local computer.

The production server validates the loopback host and browser origin, but the
WebSocket does not use a login or encryption. Do not bind it to a public
interface or expose port `8090` to an untrusted network.

## KSP write boundary

Telemetry, alarms, Notes, and planner calculations remain read-only. Mission
Control exposes separate guarded commands to switch to the selected vessel,
edit its name or Tracking Station type, recover it when KSP permits, or
terminate it after destructive confirmation. Terminating a crewed vessel names
every Kerbal who would be killed before confirmation.

Mission Control does not execute burns, warp, steer, stage, change throttle, or
edit Notes and alarms.

Maneuver-node creation is also available as a separately guarded KSP write:

1. it is available only for a compatible saved transfer assigned to the active
   craft;
2. **Check maneuver** creates a connection-bound preview without changing KSP;
3. **Create KSP node** requires a separate click and creates one validated
   maneuver node;
4. a reload, reconnect, or changed plan requires another preview.

The optional ESP32 bridge is separate. It can stage or trigger the abort action
group after its physical arm checks. Test that path on a disposable craft.

## Local data

Mission Control stores launcher settings, Notes favorites, planner libraries,
update state, and DLL backups under `%LOCALAPPDATA%\WoobiesMissionControl`.
Planner writes use revision checks and backup recovery so connected dashboard
tabs share one local library.

The extracted Dashboard folder also contains its package-local Python
environment and runtime logs. Logs and settings can include local filesystem
paths; review them before posting them publicly.

## Updates and DLL repair

The launcher can make a cached HTTPS request to GitHub's public Releases API.
It sends no Mission Control telemetry or GitHub authentication token. Automatic
checks can be disabled.

For an explicitly confirmed managed update, the launcher accepts only a stable
immutable release from the canonical Mission Control repository. It verifies
GitHub and sidecar SHA-256 digests plus the complete archive manifest before an
external helper replaces package-managed files. The helper keeps a complete
backup, verifies the result, rolls back failures, and records enough state to
recover an interrupted transaction on the next launch.

Managed update staging, backup, journal, and diagnostic files remain under the
extracted package's `.wmc-update` folder. Package-local environments, settings,
logs, planner data, and unknown files are excluded from managed ownership. The
updater does not use the selected KSP path and never writes live KSP
`GameData`.

Install / Repair is limited to the four Mission Control service paths. It
refuses to run while KSP is open, creates backups, verifies replacements, and
removes only known superseded bridge copies.
