# Flight Dashboard

> Applies to Woobie's Mission Control v0.4.3.

<p align="center">
  <a href="https://raw.githubusercontent.com/SacredWoobie/woobies-mission-control/v0.4.3/docs/images/v0.4.3/flight-dashboard-mission-planning.png">
    <img src="https://raw.githubusercontent.com/SacredWoobie/woobies-mission-control/v0.4.3/docs/images/v0.4.3/flight-dashboard-mission-planning.png" width="900" alt="Woobie's Mission Control v0.4.3 Flight dashboard with science and systems controls">
  </a>
</p>

The Flight view keeps the active vessel's important telemetry and assigned
mission plan visible on a second display. Most data is read-only. The dashboard
can create one explicitly previewed transfer node; executing that node and all
other flight actions remain in KSP.

## Panels

| Panel | Information |
| --- | --- |
| Time & Comms | Universal time, mission elapsed time, link state, and optional RemoteTech delay |
| Ascension | Navball, heading, pitch, roll, SAS source/mode, throttle, altitude, orbit, speeds, and sparklines |
| Consumables | Vessel-total and current-stage resources using shared resource colors |
| Heat Management | System Heat loops and guarded radiator controls in kW, or automatic stock part-temperature and heat-flux monitoring in W |
| Electricity | Total output plus reactor, solar, RTG, alternator, fuel-cell, and other contributors; reactor status and controls when supported |
| Science | Recoverable/transmittable experiments plus actionable onboard research-lab status, controls, and alarms |
| Staging Analysis | Atmospheric or vacuum delta-v, TWR, burn time, and per-stage results |
| Mission Plan | Remaining budget, craft reserve, mission steps, and transfer readiness for the assigned craft |
| Target | Target orbit, distance, relative velocity, and docking alignment when available |
| Pinned note | One optional read-only note selected from the Notes drawer |

## Ascension and SAS

The navball uses the familiar blue sky and ochre ground treatment. Sparklines fill their available chart width and begin accumulating from the moment the feed connects.

The gray SAS tile reports:

- **SAS** when stock SAS is active;
- **Smart A.S.S (MechJeb)** when MechJeb controls attitude;
- **Off** when neither source is active.

When Smart A.S.S is active, KSP can briefly toggle stock SAS before MechJeb takes control again. The dashboard filters that transient state rather than flashing the wrong source.

## Staging mode

Use **VAC** or **ATMO** in Staging Analysis. The active choice is blue and applies to summary and per-stage values. Atmospheric results depend on the current flight conditions; vacuum results show the vacuum simulation.

Each stage shows its KSP stage number, start-to-burnout TWR range, and estimated
burn time. The summary uses the active vessel and current reference body.

## Electricity and reactors

Electricity reconciles total generation with reactor, solar, RTG, alternator,
fuel-cell, and other sources. Stock solar modules and
`ModuleCurvedSolarPanel` arrays are included, covering Near Future Solar curved
panels. Rapid reactor changes are sampled defensively so they do not appear as
a transient `Other` source.

Reactor Detail supports stock-compatible fission reactors and Far Future
Technologies fusion reactors. It can show output, throttle, temperature,
fission integrity, fusion startup-charge progress, and remaining life based on
the limiting shared fuel. Each reactor uses stable part identity and a
context-sensitive native control: fission start/stop, or fusion charge, start,
and stop according to its current phase.

## Heat-loop controls

For System Heat loops, **ACTIVATE** starts and extends every registered
radiator. When every controllable radiator is online, **DEACTIVATE** retracts
and stops the set. Commands revalidate the active vessel, loop, exact radiator
membership, and aggregate action before calling KSP.

An online radiator set whose parts expose no native retract or shutdown action
is labeled **NON-RETRACTABLE**. It is still cooling normally; the label explains
why the dashboard cannot offer a button. Older System Heat services and stock
thermal fallback remain display-only.

## Science laboratories

The Science panel always summarizes recoverable experiments. If the vessel has
research labs, each lab adds stored-data and science capacity, crew and
scientist readiness, current production, and a decay-aware time-to-full
estimate. Vessels without a lab omit this non-actionable section.

Lab controls invoke the matching stock PAW actions. **Start Research** and
**Stop Research** control the selected converter; **Transmit Science** sends
only accumulated lab science and never the experiments stored as research
data. One-shot capacity alarms support saved 30- or 60-minute lead defaults,
preferring Kerbal Alarm Clock and falling back to KSP's stock alarm manager.

## Mission progress

An assigned Delta-V or Resonant Orbit plan appears as a normal Flight panel.
Mission steps are checked off by the player; Mission Control does not infer that
a burn or deployment is complete merely because time has passed.

The transfer-readiness header remains visible when its details are collapsed.
Select the arrow beside the live READY/HOLD state to show or hide the readiness
checks without hiding the rest of the pinned plan.

For a saved MechJeb departure, **Check maneuver** compares the planned transfer
with the active parking orbit. **Create KSP node** appears only after a fresh
preview passes the readiness checks. See [Mission Planning](Mission-Planning)
for the complete workflow.

## Panel collapse behavior

Use a panel's hide control to collapse it. A compact instrument icon appears on the left rail; select that icon to restore the panel. Visibility choices persist in browser storage.

The Flight restore icons represent the panel rather than using text: clock, navball, fuel gauge, thermometer, lightning bolt, flask, stylized delta-v, bullseye, notebook, and thumbtacked notebook.

- Datalink starts collapsed after a successful connection.
- Notes remains independently available below Datalink.
- A pinned note, when present, is restored from the bottom of the Flight panel icon list.

## Responsive layout

The dashboard uses the same telemetry in landscape and portrait. Landscape fills multiple columns across a normal 1080p monitor. Portrait reorganizes the panels into narrower columns and uses bounded internal scrolling for long content rather than allowing one list to stretch the entire page.

See [Notes and Panel Customization](Notes-and-Panel-Customization) for Notes, pinning, favorites, and layout persistence.
