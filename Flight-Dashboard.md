# Flight Dashboard

> Applies to Woobie's Mission Control v0.7.0.

<p align="center">
  <a href="https://raw.githubusercontent.com/SacredWoobie/woobies-mission-control/v0.7.0/docs/images/v0.7.0/flight-damage-monitor.png">
    <img src="https://raw.githubusercontent.com/SacredWoobie/woobies-mission-control/v0.7.0/docs/images/v0.7.0/flight-damage-monitor.png" width="900" alt="Woobie's Mission Control v0.7.0 Flight Monitor with its instrument plate, DAMAGE annunciator, and focused broken-part report">
  </a>
</p>

Flight keeps core vessel state visible beside one of two operational
workspaces. A shared instrument plate combines MONITOR/PLAN selection, Master
Warning, five annunciators, and workspace rebalance without displacing the
active panels. Most data is read-only. Mission Control can clear the currently
revalidated target and create one separately confirmed maneuver node; executing
burns, steering, staging, throttle, and every other flight action remain in KSP.

## Persistent vessel state

- **Ascension** — telemetry-projected spherical navball, heading, pitch, roll,
  SAS source and mode, throttle/thrust state, altitude, orbit, and speeds.
- **Consumables** — authoritative vessel-total stock and mod resources. Missing
  or incomplete polls are shown as unavailable rather than stale current data.
- **Staging Analysis** — atmospheric/vacuum delta-v, live TWR, burn time, and
  per-stage results. Large vehicles group distant powered stages behind an
  expandable range while keeping the active and nearby stages visible.

The navball projects the live attitude onto a clipped blue/ochre sphere with a
true horizon, curved coordinates, heading-aware cardinals, and KSP-style
aircraft marker. It is an instrument rather than a decorative image.

## Monitor workspace

| Panel | Information and actions |
| --- | --- |
| Electricity | Total generation and reactor, solar, RTG, alternator, fuel-cell, and other contributors; guarded reactor controls when supported |
| Heat Management | System Heat loops and guarded radiator controls in kW, or stock part-temperature and heat-flux monitoring in W |
| Science | Recoverable/transmittable experiments, research-lab state and controls, and optional capacity alarms |
| Target | Target orbit, distance, relative velocity, docking alignment, and a guarded **UNSET TARGET** action |

Electricity's **Reactors** row opens detail inside the same bounded panel and
returns focus to the row when closed. Heat loop detail behaves as an accordion,
and long reactor or loop collections scroll inside their panel.

Science's experiment detail likewise replaces the bounded lab-data region
without changing the surrounding layout. Lab controls invoke the matching stock
PAW actions; transmitting lab science never transmits experiments stored as
research data.

## Plan workspace

Pinned Delta-V plans, Resonant Orbit plans, and mission notes appear in **PLAN**.
The workspace remains empty until one of those items is assigned or pinned.

Mission steps are checked off by the player. For a saved MechJeb departure,
**Check maneuver** compares the plan with the current active orbit. **Create KSP
node** appears only after that fresh preview passes its readiness checks. A
reload, reconnect, vessel change, or recalculation invalidates the preview and
requires another check. Mission Control creates exactly one node and never
executes the burn.

<p align="center">
  <a href="https://raw.githubusercontent.com/SacredWoobie/woobies-mission-control/v0.7.0/docs/images/v0.7.0/flight-plan-workspace.png">
    <img src="https://raw.githubusercontent.com/SacredWoobie/woobies-mission-control/v0.7.0/docs/images/v0.7.0/flight-plan-workspace.png" width="900" alt="Woobie's Mission Control v0.7.0 Flight Plan workspace">
  </a>
</p>

See [Mission Planning](Mission-Planning) for the complete planning and maneuver
workflow.

## Master Caution

The permanent HEAT, REACTOR, COMMS, POWER, and DAMAGE indicators summarize actionable
vessel-wide conditions:

- a new active condition is red and lights Master Caution;
- acknowledging an active condition changes it to amber;
- a cleared condition rearms for a later episode;
- dashboard-feed interruptions remain in diagnostic history without lighting
  Master Caution.

The acknowledgement/history drawer is keyboard accessible. Source-backed
unavailable and not-applicable states remain distinct from a valid healthy
reading.

### DAMAGE monitoring

DAMAGE raises Master Warning for authoritative broken-part conditions and for
unexpected part losses that remain actionable in the current vessel branch.
Opening it identifies affected part groups and preserves cleared loss history.
Normal staging, undocking, clamp release, EVA construction, and fairing jettison
remain quiet. WoobiesControlStats `0.2.21` supplies the packed persistent view;
older service sets retain the narrower stock fallback without inventing loss
history.

## SAS and throttle sources

The SAS strip reports stock SAS, MechJeb Smart A.S.S, or Off. Brief stock-SAS
toggles during a MechJeb handoff are filtered to avoid a false source flash.

The throttle readout normally follows KSP's vessel control. For mod-controlled
engines that produce thrust while that stock control remains zero, the dashboard
uses limiter-adjusted current versus available thrust as a source-backed
fallback instead of incorrectly reporting idle thrust.

## Panel and utility behavior

Ascension, Consumables, and Staging Analysis remain persistently expanded.
Monitor and Plan panels collapse in place, retaining useful status and native
controls; restoring one automatically selects its owning workspace. **Rebalance**
recomputes the current workspace's lane placement without remounting its panels.

The utility rail opens Datalink, Notes, and planning tools. Datalink can refresh
or disconnect only the dashboard WebSocket; it does not stop Python, kRPC, or
KSP. Notes remains read-only and a pinned note appears in Plan.

## Responsive layout

Wide screens place persistent vessel state beside the active workspace. Narrow
landscape and portrait layouts stack or reduce lanes while retaining bounded
internal scrolling for long tables and details. Keyboard tab selection supports
Left/Right, Home, and End, and inactive workspaces leave the accessibility flow
while preserving their mounted state.
