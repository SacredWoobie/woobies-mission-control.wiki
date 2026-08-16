# Mission Control Overview

> Applies to Woobie's Mission Control v0.8.0.

<p align="center">
  <a href="https://raw.githubusercontent.com/SacredWoobie/woobies-mission-control/v0.8.0/docs/images/v0.7.3/mission-overview-catppuccin-portrait.png">
    <img src="https://raw.githubusercontent.com/SacredWoobie/woobies-mission-control/v0.8.0/docs/images/v0.7.3/mission-overview-catppuccin-portrait.png" width="900" alt="Woobie's Mission Control v0.8.0 program overview">
  </a>
</p>

Space Center and Tracking Station scenes show one program-level dashboard with
transfer windows, fleet, roster, alarms, contracts, and guarded actions for the
selected vessel. Economy and contract fields follow the current save mode so
Science and Sandbox saves do not reserve empty career-only space.

## Program status and transfer windows

The header gives the most decision-relevant program status first: current game
time, relevant economy values, and contract/fleet context supported by the
current scene. Universal time is KSP's continuous numeric time, not a wall-clock
date.

The interplanetary window board uses the live game's body catalog and MechJeb
transfer planner. A pristine board calculates automatically when MechJeb becomes
available, but it will not take over an existing calculation. Refresh and cancel
controls affect the board only; calculating windows never switches vessels or
creates a maneuver. Supported planet packs appear from the running game.

## Active vessels

Tracked craft are grouped outward through the live solar hierarchy: the system
primary first, then each planet with its moons immediately following. Body groups
can be collapsed without hiding the rest of Mission Control.

Search, type filters, and sphere-of-influence filters narrow the fleet while
preserving source-backed counts. Normal craft categories include probes, rovers,
landers, ships, stations, bases, planes, relays, and optional debris. Flags,
EVAs, space objects, sites, and other non-craft categories remain omitted.

Selecting a vessel opens a briefing keyed by kRPC object identity, so duplicate
names remain distinct. When KSP supplies the fields, the briefing combines:

- apoapsis, periapsis, inclination, period, and eccentricity;
- roster-backed crew names and roles;
- the next linked alarm or mission event;
- three equal command positions for switch, edit, and recover/terminate.

### Guarded vessel actions

- **Switch to Vessel** revalidates the exact tracked craft before making it
  active.
- **Edit Vessel** revalidates identity before changing the name, Tracking
  Station type, or both.
- **Recover Vessel** appears only when KSP's stock recoverability rule allows
  recovery and uses KSP's normal recovery path.
- **Terminate Vessel** appears when recovery is unavailable. It requires
  WoobiesControlStats `0.2.21`, destructive confirmation, and fresh identity,
  recoverability, and crew checks. Every Kerbal who would be killed is named.

Docking, scene changes, reconnects, or vessel replacement can invalidate a
pending action. Select the vessel again rather than retrying against stale
detail.

## Astronaut roster

Roster-wide available, assigned, and lost totals remain visible in the header
while search and filters change the readable table below. Filter by status,
profession, and experience; sort by name, status, job, level, assignment, or
flight count. Fallen Kerbonauts receive a subtle honor star.

## Upcoming alarms

Stock and Kerbal Alarm Clock Updated alarms remain separate from contracts.
They are merged by universal time, sorted soonest first, labeled by source and
type, and bounded by an internal scroll. KAC's internal `Raw` type is displayed
as **Date / Time**. The integration is read-only.

## Active contracts

The compact contract list shows status and, when available, a low-noise
time-remaining countdown. It uses days and hours for longer spans, switches to
minutes below one day, and omits the field entirely when the service cannot
provide an authoritative deadline. Selecting a contract promotes a focused
reader into the full right column while retaining a persistent contract rail.
The reader can include source-backed synopsis, objectives, collapsible flavor
copy and technical conditions, the absolute KSP due date and universal time,
rewards, and notes when KSP exposes them.

<p align="center">
  <a href="https://raw.githubusercontent.com/SacredWoobie/woobies-mission-control/v0.8.0/docs/images/v0.7.0/active-contract-focus.png">
    <img src="https://raw.githubusercontent.com/SacredWoobie/woobies-mission-control/v0.8.0/docs/images/v0.7.0/active-contract-focus.png" width="900" alt="Woobie's Mission Control v0.8.0 focused Active Contracts reader with absolute due date">
  </a>
</p>

Use **BACK**, Escape, or an outside click to return to the compact dashboard.
Focus returns to the selected contract, and directly switching contracts resets
the reader to the top.

## Refresh and layout behavior

Current time remains lightweight and live while economy, contracts, alarms,
fleet, and roster use independent polling tiers. Fleet polling slows as tracked
object count grows. Tables and long readers scroll internally so one collection
does not stretch the whole dashboard.

The five main overview surfaces—Transfer Windows, Active Vessels, Astronaut
Roster, Upcoming Alarms, and Active Contracts—remain consistently available.
They no longer hide into a restore rail. Portrait and short-landscape layouts
reflow those same surfaces without changing their meaning.
