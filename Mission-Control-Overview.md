# Mission Control Overview

> Applies to Woobie's Mission Control v0.4.3.

<p align="center">
  <a href="https://raw.githubusercontent.com/SacredWoobie/woobies-mission-control/v0.4.2/docs/images/v0.4.2/space-center-overview.png">
    <img src="https://raw.githubusercontent.com/SacredWoobie/woobies-mission-control/v0.4.2/docs/images/v0.4.2/space-center-overview.png" width="900" alt="Woobie's Mission Control v0.4.2 Space Center overview">
  </a>
</p>

Space Center and Tracking Station scenes show a program overview with guarded
actions for the selected vessel. Economy fields automatically follow the
current save mode, so Science or Sandbox saves do not reserve empty space for
unavailable career values.

## Transfer windows

The interplanetary window board uses the live game's body catalog and MechJeb
transfer planner. A pristine empty board calculates automatically after
MechJeb becomes available. It waits rather than taking over an existing
transfer-planning job, and its header control can refresh or cancel the current
calculation. Calculating windows does not change the active vessel or create a
maneuver. Supported planet packs appear automatically.

The board is intended for program-level scheduling. Open the Delta-V planner
when you need a saved multi-leg mission or a selectable porkchop plot.

## Program status

- Current game time and universal time.
- Funds, science, and reputation when relevant.
- Active, offered, completed, and failed contract counts.
- Active contract cards when contracts apply to the save.

Universal time is KSP's continuous numeric time value and is shown with thousands separators. It is not a wall-clock date.

## Active vessels

Search, filter by sphere of influence, and sort by name, type, mission elapsed time, SOI, or status. Tracking Station-style type buttons can include or exclude several types at once:

1. Debris — tracked but off by default
2. Probes
3. Rovers
4. Landers
5. Ships
6. Stations
7. Bases
8. Planes
9. Relays

EVAs, flags, space objects, unknown objects, sites, and other non-craft categories are intentionally omitted.

Selecting a vessel opens its orbit detail by kRPC object ID rather than relying
on the vessel name; two craft with the same name remain distinct. The detail
can show apoapsis, periapsis, inclination, period, and eccentricity when KSP
supplies them.

## Guarded vessel actions

- **Switch to Vessel** makes the selected tracked craft active after its exact
  object identity is revalidated.
- **Edit Vessel** changes the name, Tracking Station type, or both. The modal
  offers the nine normal craft types and keeps the rest of the dashboard
  visible but inert until Save or Cancel.
- **Recover Vessel** appears only when KSP's stock recoverability rule permits
  recovery and uses KSP's normal recovery path.
- **Terminate Vessel** appears when recovery is unavailable. It requires
  the packaged WoobiesControlStats `0.2.6`, a destructive confirmation, and a fresh identity,
  recoverability, and crew check. If the craft is crewed, every Kerbal who would
  be killed is named in the confirmation.

Docking, scene changes, reconnects, or other identity changes can invalidate a
pending action. Select the vessel again instead of retrying against stale
detail.

## Astronaut roster

Search and filter by assigned, available, or dead status; profession; and
experience level. Sort by name, status, job, level, assignment, or flight count.
Fallen Kerbonauts receive a subtle honor star.

## Upcoming alarms

Stock alarms and Kerbal Alarm Clock Updated alarms are merged by universal time, sorted soonest first, and labeled by source. KAC's internal `Raw` alarm type is presented as **Date / Time**.

The integration is read-only. `WoobiesControlStats` contains a scene-safe bootstrap that attaches the KAC kRPC bridge after KAC's API becomes ready, avoiding the plugin load-order race seen in early development.

## Refresh behavior

Mission Control deliberately does not scan every collection every telemetry frame:

- current time remains lightweight and live;
- economy, contracts, alarms, vessels, and roster use independent caches;
- fleet polling slows from roughly 5 seconds toward 30 seconds as the tracked-object count grows.

Vessel and roster tables scroll internally. Landscape caps them so Upcoming Alarms stays in the first screenful; portrait allows taller table regions while retaining a maximum height.

## Collapse behavior

Active Vessels, Astronaut Roster, and Upcoming Alarms can collapse to rocket, suited-Kerbonaut, and alarm-clock icons on the left rail. The Woobie's Mission Control header, program totals, and contracts remain fixed.
