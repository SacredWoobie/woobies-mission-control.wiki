# Network and Safety

## Local dashboard

Version 0.8.0 serves its compiled browser files and WebSocket telemetry from
`127.0.0.1:8090` by default. With trusted-LAN access off, both the interface
and telemetry remain on the local computer.

The loopback listener accepts loopback peers only and validates the Host and
browser Origin for the listener reached. It remains available when trusted-LAN
access is enabled, so **Open dashboard** can still open the local view.

## Optional trusted-LAN dashboard

The launcher can add a second listener on one selected active RFC1918 private
IPv4 address. It does not replace or redirect the loopback listener.

This LAN listener has **no authentication and no encryption**. A trusted peer
can view telemetry, finances, contracts, Notes, and vessel information and can
issue every dashboard command available locally, including vessel recovery or
termination, system controls, and maneuver-node creation. Treat this as a
command-capable control interface, not a read-only telemetry broadcast.

Use it only when every device on the selected network is trusted:

1. select **Allow local network access**;
2. choose an active private IPv4 address, using **Refresh** when adapters have
   changed;
3. read the **Enable trusted-LAN dashboard access?** warning and choose
   **Enable LAN access**;
4. optionally select **Remember that I understand this warning**. The checkbox
   is off by default, so otherwise the warning returns on every off-to-on
   transition;
5. click **Start** again, then use **Copy LAN URL** for the trusted device.

Changing LAN enablement or the selected address stops a running feed. This
prevents the visible settings from differing from the active listeners. While
LAN access is enabled, **Start** does not automatically open a browser on the
host; use **Open dashboard** for an explicit local loopback tab.

Mission Control rejects loopback, wildcard, public, stale, and unavailable LAN
selections. Each listener validates its actual peer, Host, and WebSocket Origin:
the local listener accepts loopback peers, and the selected LAN listener
accepts private peers. These checks reduce accidental exposure but are not a
substitute for authentication or transport encryption.

Mission Control does not create or change Windows firewall rules. If Windows
prompts, allow Python/Mission Control on **Private networks only**, never Public
networks. Verify the selected adapter on VPN or multi-network computers. Never
forward port `8090` through a router or expose it through a public firewall
profile, VPN route, public hotspot, or the internet. Authentication, TLS,
internet exposure, and IPv6 are not supported.

## KSP write boundary

Reading telemetry, alarms, Notes, and planner calculations does not change KSP.
Mission Control also exposes separate guarded commands to switch to the selected vessel,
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
