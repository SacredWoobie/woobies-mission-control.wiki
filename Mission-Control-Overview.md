# Mission Control Overview

> Applies to Woobie's Mission Control v0.4.0.

<p align="center">
  <a href="https://raw.githubusercontent.com/SacredWoobie/woobies-mission-control/v0.4.0/docs/images/v0.4.0/space-center-overview.png">
    <img src="https://raw.githubusercontent.com/SacredWoobie/woobies-mission-control/v0.4.0/docs/images/v0.4.0/space-center-overview.png" width="900" alt="Woobie's Mission Control v0.4.0 Space Center overview">
  </a>
</p>

Space Center and Tracking Station scenes show a read-only program overview. Economy fields automatically follow the current save mode, so Science or Sandbox saves do not reserve empty space for unavailable career values.

## Transfer windows

The interplanetary window board uses the live game's body catalog and MechJeb
transfer planner. Refreshing it calculates the next ideal departure to each
eligible destination without changing the active vessel or creating a maneuver.
Supported planet packs appear automatically.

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

## Astronaut roster

Search and filter by assigned, available, or dead status; profession; and experience level. Sort by name, status, job, level, experience, or flight count. Fallen Kerbonauts receive a subtle honor star.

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
